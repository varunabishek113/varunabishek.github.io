---
title: "Juuri: Turning Plain Text into a Cited, Time-Aware Knowledge Graph"
description: "A plain-language guide to Juuri, a lightweight Python library that turns text into a cited, time-aware knowledge graph for RAG, complete with every function, practical use cases, and honest trade-offs."
date: 2026-12-17
tags: [python, rag, knowledge-graph, llm, ollama, juuri]
---

# Juuri: Turning Plain Text into a Cited, Time-Aware Knowledge Graph

Juuri (Finnish for "root") is a lightweight, dependency-free, in-memory Python library for knowledge-graph RAG. It takes plain text, pulls out structured subject-predicate-object facts with an LLM, checks them against a rulebook (your schema), tracks where each fact came from and when it was true, and returns token-budgeted, cited context for an LLM to read.

Think of it like a very strict librarian reading through your documents. She writes every fact on an index card—`Alice -> works_for -> Acme`—notes the exact file, paragraph, confidence score, and date range on the back, and throws out anything that breaks your rules. When you ask a question, she pulls only the cards you need, keeps the page numbers attached, and stops handing them over the second you hit your word limit.

---

## 1. Every function and class, stage by stage

### Stage A: Storing facts

| Class / Function | What it actually does |
| :--- | :--- |
| `TripleStore` | The filing cabinet holding all your facts. |
| `TripleStore.add(...)` | Files one fact. Checks that confidence sits between 0 and 1, parses dates, checks that the start date comes before the end date, maps known nicknames to the official name, and validates against your schema. If the same fact shows up in a new source, it attaches a new source note instead of creating a duplicate card. |
| `TripleStore.canonical(...)` | Turns a nickname or alias into the official entity name. |
| `Interner` | Gives every distinct string a number and reuses it for repeats to save memory and speed up lookups. |
| `Provenance` | The receipt for each fact: evidence, confidence, chunk reference, and validity period. |
| `parse_date`, `parse_as_of` | `parse_date` fills in partial dates (`"2016"` becomes `2016-01-01`, or `2016-12-31` for an end date). `parse_as_of` accepts only full dates, because a partial date does not point to a single day. |
| `as_of` / `covers()` | Your time filter: checks whether a fact was true on a specific day. |

### Stage B: The rulebook (Schema)

You declare what is allowed with the `Schema` constructor, which raises `SchemaError` if the input is malformed.

* **Classes and types:** Set the allowed entity types (`Person`, `Company`) and bind each relation to a domain/range pair, so `works_for` only connects a `Person` to a `Company`. `is_a(cls, ancestor)` handles class inheritance and rejects cycles.
* **Inference rules:** `transitive` and `symmetric` are simple flags. `implies:OTHER` and `inverse:OTHER` point to another relation you also declared.
* **Constraints:** `functional` (one subject, at most one object), `inverse_functional` (one object, at most one subject), and `exclusive:OTHER` (two relations cannot both hold for the same pair). `add()` still lets conflicting facts in so your ingestion pipeline doesn't crash halfway; conflicts show up when you run `conflicts()` or `validate()`.
* **Serialization:** `to_dict()` and `from_dict()` save and rebuild a schema as plain data, re-validating on load.

### Stage C: Reading your documents (Ingestion)

| Class / Function | What it actually does |
| :--- | :--- |
| `chunk_text` | Splits text at blank lines into chunks up to `max_chars` (default 2000). Over-long paragraphs get sliced. |
| `build_prompt` | Writes the extraction prompt for the LLM using your schema's classes and relations. |
| `extract_triples` | Runs the whole loop: chunk, prompt, call the LLM, parse, and tag each fact with its chunk. |
| `parse_triples` | The quality gate on LLM replies. Rejects bad JSON, requires non-empty fields, defaults missing confidence to `1.0` (clamped to `0–1`), and drops unreadable dates or schema violations. |
| `OllamaLLM(model, host, timeout)` | Talks to a local Ollama server (`http://localhost:11434`, 120s timeout) with temperature `0` and JSON output for repeatable results. |
| `OllamaEmbedder(model, ...)` | Turns text into vectors in batches for similarity search. |
| Custom backends | Any object with `complete(prompt) -> str` works as an LLM, and any with `embed(texts)` works as an embedder. You're not locked to Ollama. |
| `LLMError`, `ExtractionError` | Error types for network/LLM failures and bad extraction output. |

### Stage D: Asking questions (Retrieval)

* `cosine(a, b)` measures vector similarity (returns `0.0` if either vector is zero), and `top_seeds` finds the entities closest to your question.
* Graph expansion (`_steps`) walks outward from those seeds in the `"out"`, `"in"`, or `"both"` direction, optionally filtered by predicate and date.
* `store.retrieve(question, embedder, ...)` runs the main retrieval call using tunable settings: `seeds`, `hops`, `expand`, `direction`, and `min_score`.
* Results come back in `Hit`, `Fact`, and `Hits`. `Hits.to_context(...)` builds the final prompt block in rank order, adds validity notes and citations, appends raw text when `passages=True`, and skips lines that would blow past your token budget (`estimate_tokens` counts roughly one token per four characters).

### Stage E: Structured queries and path tracing

`parse_query` turns a JSON string into a query, `validate_query` checks it against your schema, and `run_query` executes it. A plain-English question via `store.ask()` goes through the exact same LLM-to-JSON validation loop.

* `match`: finds facts fitting patterns (`?x` marks a blank), capped at 5 patterns and 1000 rows.
* `root_cause`: walks backward from an entity to find where a chain started.
* `blast_radius`: walks forward to see downstream impact.
* `paths`: finds chains between a source and a target.

Results return as `Row`, `QueryResult`, or `Chain`. `Chain` sets `cyclic=True` if a walk revisits an entity and `truncated=True` if `max_hops` stopped it early; `Chain.to_context(title)` renders it as numbered, cited steps.

### Stage F: Big-picture summaries (Communities)

* `louvain(adj, resolution)` groups densely connected entities. Above `1.0` gives smaller, tighter groups; below `1.0` gives broader ones.
* `split_components` breaks apart any disconnected stragglers.
* `Community` and `Summary` hold the cluster and its 2–4 sentence cited LLM summary. Summaries are cached by the exact facts covered, so unchanged clusters skip new LLM calls.

### Stage G: Trust, quality, and evaluation

* `verify(answer, schema, llm, hits, canon)` pulls claims out of an LLM's answer and checks each against retrieved facts, marking them `SUPPORTED`, `UNSUPPORTED`, or `UNCHECKED` (when the relation isn't in your schema). `grounded` is `True` only when every claim is supported, and `score` is the share supported.
* `find_conflicts()` flags contradictions only when validity periods overlap, so a normal job change won't trigger a false alarm. Undated facts produce a `"possible"` conflict. `Conflict.cross_source` is `True` when conflicting facts come from different documents, and `ConflictReport.to_context()` makes it prompt-ready.
* Entity resolution (`name_score`, `MergeCandidate`, `suggest_merges`, `merge`, `add_synonym`, `link`, `link_reviews`) scores duplicates—`1.0` for identical word sets, `0.9` if the shorter name's words sit inside the longer name, otherwise spelling similarity above threshold—and queues ambiguous cases for human review instead of merging silently.
* `evaluate_retrieval()` / `evaluate()` and `tune()` score your setup against gold questions with hit rate, coverage, precision, MRR, and context coverage, and use a `missing` field to separate ingestion gaps from retrieval misses.

### Stage H: Saving and exporting

* `dump` / `write` / `read` (and `save()` / `load()`) write the whole store atomically as JSON (gzipped if the filename ends in `.gz`). Plain JSON means loading can never run arbitrary code. Corrupt files raise `PersistenceError`.
* `to_turtle(base, include_provenance)` exports to RDF Turtle using OWL 2 vocabulary (readable in Protégé or `rdflib`), with optional provenance statement nodes. `import_turtle()` loads existing Turtle/OWL/SHACL ontologies back in.
* `to_networkx` does a one-way conversion to a `networkx.MultiDiGraph` (optional dependency).

---

## 2. Eight practical use cases you can actually build

### 1. Incident and root-cause analysis over postmortems

Ingest postmortems, runbooks, and incident tickets into a graph of `Service`, `Incident`, and `Cause` entities linked by `CAUSED_BY` and `AFFECTED`.

```python
schema = jr.Schema(
    classes=["Service", "Incident", "Cause"],
    relations={"CAUSED_BY": ("Incident|Cause", "Cause"), "AFFECTED": ("Incident", "Service")},
)
store.ingest(postmortem_docs, llm)
for chain in store.root_cause("Login timeout"):
    print(chain.to_context("ROOT CAUSE CHAIN"))
store.blast_radius("Disk full")  # what did this break downstream?
```

**Why it fits:** Vector search can grab a paragraph about a timeout, sure, but it struggles to stitch together a multi-hop chain. `root_cause`, `blast_radius`, and `paths` are built right in, every hop carries citations back to the source doc, `cyclic=True` catches circular causation instead of looping forever, and `store.ask("What caused the login timeout?", llm)` lets on-call engineers ask in plain English.

### 2. Compliance and policy Q&A with audit trails

Ingest regulations, internal policies, and contracts, then gate every answer before a user sees it.

```python
hits = store.retrieve(question, embedder, seeds=3, hops=2)
answer = my_llm.complete(hits.to_context(tokens=3000) + question)
v = store.verify(answer, hits, llm)
if not v.grounded:
    flag_for_human_review(v.unsupported)
```

**Why it fits:** `verify()` breaks the LLM's draft into individual claims and marks each as `supported`, `unsupported`, or `unchecked`. Combined with chunk-level `Provenance`, every claim traces back to the exact paragraph that justified it—essentially the baseline requirement in regulated work.

### 3. Time-aware organizational and personnel knowledge

Track reporting lines, roles, and assignments across announcements and HR documents.

```python
store.add("Kohli", "CAPTAINED", "CSK", valid_from="2008", valid_to="2015")
store.add("Kohli", "CAPTAINED", "RPS", valid_from="2016", valid_to="2017")
store.find("Kohli", "CAPTAINED", as_of="2016-06-01")  # returns RPS only
store.add_membership("Kohli", "Captain", valid_from="2013", valid_to="2021")
```

**Why it fits:** Standard RAG treats a 2015 doc and a 2026 doc as equally current. Juuri's `valid_from`/`valid_to` with `as_of` filters out expired facts, `history(entity)` builds a clean timeline per person, and `conflicts()` flags overlapping contradictions under `inverse_functional` while even suggesting `succession` repairs via `end_fact()`.

### 4. Multi-source entity deduplication (CRM and vendor data)

Clean up records where the same entity shows up under three different spellings across spreadsheets and PDFs.

```python
store.suggest_merges(min_embedding=embedder)
store.merge("Dhoni", "MS Dhoni")
store.add_synonym("Chennai Super Kings", "CSK", "Chennai")
store.ingest(new_docs, llm, link=True)
for r in store.link_reviews():
    print(r.to_context())  # human reviews ambiguous matches
```

**Why it fits:** `link()` scores candidates using both lexical and embedding similarity, auto-links only when the confidence margin is clear, and queues borderline cases for `review_link()`. Nothing gets merged silently, and once linked, aliases work across `find`, `paths`, and `verify`.

### 5. Broad "tell me about X" corpus summaries

For questions about an entire theme across dozens of tickets or papers rather than one isolated fact.

```python
store.communities(min_size=2)
store.summarize_communities(llm)
print(store.global_context("Tell me about the Bangalore team", embedder, llm, k=3, tokens=2000))
```

**Why it fits:** You get the GraphRAG-style global sensemaking pattern via built-in Louvain clustering without spinning up a heavy indexing pipeline. Because summaries are cached by the exact facts covered, unchanged clusters do not burn extra LLM calls when new docs arrive.

### 6. Schema-evolving domains where vocabulary isn't known upfront

Useful for messy domains like medical notes or legal filings where you can't predefine every relation on day one.

```python
store.ingest(docs, llm, learn=True)
for s in store.suggest_ontology(min_support=3):
    print(s.to_context())
store.accept(s)  # or accept_relation / accept_class
```

**Why it fits:** With `learn=True`, unknown relations land in quarantine instead of getting dropped or polluting your graph. They get grouped by support across chunks, with domain/range inferred from usage. Once you accept a suggestion, `retry_quarantine()` re-processes the waiting facts—so your schema grows without losing extracted data.

### 7. Interop with existing RDF/OWL tooling

Pull in an established ontology, work in Python, and export back to standard semantic-web tools.

```python
result = jr.import_turtle("existing-ontology.ttl")
store = jr.TripleStore(schema=result.schema)
store.to_turtle("graph.ttl", base="https://data.acme.com/kg/")
store.sparql("SELECT ?p ?t WHERE { ?p rel:PLAYED_FOR ?t } LIMIT 10")
```

**Why it fits:** Import and export stay inside OWL 2 RL, SHACL shapes map to Juuri constraints, and the built-in SPARQL subset uses the same IRIs as the Turtle export. You can inspect the graph in Protégé without rewriting your queries.

### 8. Retrieval quality tuning before launch

Find out whether bad answers come from missing extraction or weak retrieval settings.

```python
ev = store.evaluate(embedder, gold_cases, seeds=2, hops=1)
for run in store.tune(embedder, gold_cases, {"hops": [0, 1, 2], "seeds": [1, 3]}):
    print(run.params, run.coverage, run.precision)
```

**Why it fits:** `evaluate()` and `tune()` report hit rate, coverage, precision, MRR, and context coverage against gold answers. More importantly, they separate "the fact isn't in the graph" (an ingestion miss) from "the fact was there, retrieval just missed it"—so you fix the actual bottleneck instead of guessing.

---

## 3. Why pick Juuri over existing libraries?

Honestly, Juuri's real advantage isn't one flashy algorithm—it's that the entire RAG loop (`extract -> validate -> resolve -> retrieve -> cite -> verify -> evaluate`) ships inside one dependency-free, in-memory package.

* **vs. NetworkX / igraph / graph-tool:** General graph libraries give you nodes, edges, and path algorithms, nothing else. In NetworkX you have to hand-roll provenance tracking, temporal `as_of` filtering, conflict detection, citation-formatted prompt building (`to_context()`), and claim-level grounding checks (`verify()`).
* **vs. rdflib / RDF triplestores:** Standards compliance is great, but `rdflib` has no concept of schema-guided LLM extraction, quarantine loops, ontology learning, or built-in vector-seed retrieval with k-hop expansion. Juuri gives you Turtle/OWL/SPARQL interop while keeping daily work in plain Python (`store.find`, `store.paths`).
* **vs. Neo4j / Memgraph / Kùzu:** With Juuri, setup is `pip install juuri`—no server, no driver management, no Cypher required for basic workflows. Graph databases win hard on scale, multi-writer access, and incremental storage, which makes them the right call once you outgrow a single machine's RAM.
* **vs. LangChain / LlamaIndex KG modules:** Most framework graph modules are thin wrappers that extract triples into an external store. They rarely bundle temporal `as_of` queries, constraint-based conflict checks, entity-linking review queues, or evaluation metrics out of the box.
* **vs. Microsoft GraphRAG:** Same community-summary idea, far lighter footprint. GraphRAG is built as a heavy indexing pipeline for massive corpora with heavy LLM spend; Juuri exposes `communities()`, `summarize_communities()`, and `global_context()` as direct library calls with fact-level caching.
* **vs. Zep / Mem0:** Those are opinionated, managed memory layers for conversational agents. Juuri is a library where you own the schema, merge decisions, local Ollama execution, and export files—which matters when auditability is the whole point.

---

## 4. Honest limitations to know before you use it

Juuri makes sense when your graph fits in memory, a single process is fine, and you value a complete RAG loop over raw scale. Here is where it stops short:

* **In-memory only:** `save()` and `load()` read and write the entire file at once. Big graphs get slow to persist, and there is no incremental or multi-process storage.
* **Brute-force vector search:** Query vectors are compared against every entity—there is no ANN index—and only entities are embedded, not edges.
* **Slow rebuilds on large graphs:** Merges and source removals rebuild the store, and `suggest_merges` compares every pair within a type.
* **Rule and verification limits:** Inference covers `transitive`, `symmetric`, `inverse`, and `implies` only (no property chains), and deleting or rewriting facts recomputes every inferred triple. `verify()` applies rules one step at a time and ignores dates, so retrieve with `as_of` first. Constraints are checked on demand by `conflicts()`/`validate()`, never blocked by `add()`.
* **Community & backend scope:** Community detection uses Louvain (not Leiden) and is untested on large graphs. Ollama is the only built-in LLM/embedder backend, though plugging in your own wrapper is straightforward.

If you're building a small-to-medium knowledge base on your laptop where every answer has to cite its source, run `pip install juuri`, define a small `Schema`, and test it on 10–20 real documents first. You'll know pretty quickly whether `extract_triples` and `verify()` save you more time than a plain vector store.

---

### Sources & notes

* [DeepWiki documentation for `kactlabs/juuri`](https://deepwiki.com/kactlabs/juuri) (README v0.5 overview, feature matrix, and Limitations L679–689).

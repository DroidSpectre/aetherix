# Independent Agent Review — OASE Engine

- **Reviewer:** OpenCode agent (independent code-first review)
- **Subject:** OASE Engine development snapshots through `OASE-v1.4.0-dev.10`
- **Date:** 2026-12-18
- **Review mode:** Static inspection, independent builds/build tests on all snapshots, targeted defect reproduction, and text-only live ingestion/query/report tests of the user's Deep Research Agent source archive
- **Intended consumer:** ChatGPT agent working on OASE

## 1. Bottom line

OASE is a separate Java codebase and technology, not an expansion of CleanSynth. CleanSynth was not modified during this review.

The implementation is real and compiles/tests cleanly, but OASE is narrower than the phrase “Offline Algorithmic Synthesis Engine” suggests:

1. It is a deterministic, dependency-free **knowledge graph, provenance store, lexical retrieval, and report-template engine**.
2. It does **not** contain semantic code understanding, a neural model, an embedding model, or answer synthesis. Its built-in extractor splits and pattern-matches prose/code as flat text.
3. Its current reports are structured deterministic templates over extracted assertions/gaps, not generated conclusions.
4. Its canonical ingestion/index/lifecycle machinery works on small inputs, but its conflict-pair algorithm is O(N²) and is run during both ingestion and every retrieval. A 36-file / 264 KB source-text corpus exhausted a 900 MB heap during ingestion; an 8-file / 66 KB subset ingested but retrieval took about 4 seconds per query and the full report suite exceeded 150 seconds.
5. One correctness defect was reproduced: mutation through `decideSameEntity` leaves the derived `KnowledgeGraphIndex` stale until an unrelated rebuild.

The repository README is substantially more candid than the title: it explicitly says no model/runtime/database/service is included, that semantic extraction is not yet included, and that this is not a final V1.4 release. The main discrepancy found in the supplied artifacts is that the bundled “Deep Research Agent” harness does not reproduce the documented 34-file run; it hardcodes only four files.

## 2. Artifacts and scope reviewed

- 15 distinct buildable OASE snapshots:
  - `v1.0.0`, `v1.1.0`, `v1.2.0`, `v1.3.0`
  - `v1.4.0-dev-topic1`, `dev.2`, `dev.3`, `dev.4`, `dev.5`, `dev.6`, `dev.7`, `dev.8`, `dev.9`, `dev.9-1`, `dev.10`
- `OASE-v1.4.0-dev.9-1` was byte-identical to `OASE-v1.4.0-dev.9`.
- All snapshots were built and tested on **OpenJDK 17.0.20.1**. This verifies the Java 17 target on an actual JDK 17 runtime, which the README notes was not separately executed in the authoring build environment.
- Compilation used `javac --release 17 -Xlint:all`; no lint warnings or errors were produced.
- Mandatory imports are only `java.*`, `javax.*`, and `org.oase.*`. No third-party libraries or external services are required.
- The review also used the user-supplied `/sdcard/Download/deep_research_agent/` source-text archive (44 files across `dev/`, `v4/`, and `v5/`), read as text only; no Python source was executed.

## 3. Build, test, and growth verification

Every distinct snapshot compiled and passed its own regression suites on JDK 17.0.20.1. `dev.9-1` reproduced `dev.9` byte-for-byte and both reported 426 passing tests.

| Snapshot | Main Java files | Main Java LOC | Passing tests |
|---|---:|---:|---:|
| v1.0.0 | 22 | 681 | 11 |
| v1.1.0 | 24 | 1,538 | 39 |
| v1.2.0 | 46 | 2,763 | 98 |
| v1.3.0 | 79 | 3,949 | 129 |
| v1.4.0-dev-topic1 | 87 | 4,617 | 139 |
| dev.2–dev.3 | 95 | 5,356 | 152 → 160 |
| dev.4 | 123 | 7,018 | 184 |
| dev.5 | 139 | 8,017 | 224 |
| dev.6 | 158 | 8,890 | 289 |
| dev.7 | 174 | 10,065 | 377 |
| dev.8–dev.10 | 177 | 10,522 → 10,681 | 424 → 430 |

Additional verified facts:

- No main Java source file was removed between consecutive snapshots. Growth is additive and monotonic by file count and LOC.
- `dev.10` contains 177 main Java files / 10,681 main LOC, 16 test files / 3,988 test LOC, and 430 passing tests.
- Documentation files grew from 1 to 29; test LOC grew from 83 to 3,988.
- The dev.10 suite breaks down as: V1 11, V1.1 28, V1.2 59, V1.3 31, Topic 1 10, Topic 2 13, Topic 3 8, Topic 4 24, Topic 5 40, Topic 6 65, Topic 7 88, Stage 7.1A 47, Stage 7.1B 2, Stage 7.1C 4 tests.
- The tests are mostly self-contained Java harness classes with printed `[PASS]`/`[PASS GROUP]` lines rather than an external build framework. They exercise the implementation, but many semantic-quality assertions are against synthetic fixture corpora authored alongside the extractor/report code.

## 4. Codebase structure and implementation character

Dev.10 composition:

- 96 public records / 103 record declarations
- 35 enums
- 6 interfaces
- 62 classes
- 131 of 177 main files are 50 lines or fewer; 59 are 15 lines or fewer
- `OaseEngine.java` is 749 lines with roughly 50 methods
- Only `OaseDemo` is unreferenced; 12 main classes are referenced only by tests
- Roughly 28 evaluation/fixture classes / 1,164 LOC live under production `src/main/java`, in addition to the 31-LOC CLI demo
- Roughly 1.4k LOC is retained V1 compatibility code (`GraphBuilder`, legacy reasoner/TF-IDF/model types, formatter, `LegacyGraphStore`)

The architecture grows by adding many small immutable value/record types and policy/service classes. That explains the monotonic file/LOC growth and high proportion of tiny files. The bulk of the code is genuinely wired into the engine, not dead demo code, but a meaningful fraction is synthetic validation scaffolding and retained compatibility.

Substantive implemented areas observed:

- Source-preserving document segmentation and exact UTF-16 evidence offsets
- Canonical unified graph with documents, spans, entities, propositions, assertions, events, and typed edges
- Persisted graph store with backward-readable formats and version checks
- Bitemporal assertion/event eligibility and conservative temporal normalization
- Lexical/inverted-index retrieval with candidate assertion scoring, bounded graph expansion, and trace explanations
- Explicit typed graph operations and bounded reasoning-session/model-adapter plumbing
- Eight deterministic report families and JSON/Markdown renderers
- Explicit document add/replace lifecycle with immutable retained revisions
- Incremental canonical index/assertion/temporal updates introduced in late dev snapshots

Important scope limits confirmed in code and behavior:

- `RuleBasedKnowledgeExtractor` is heuristic clause/pattern extraction, not syntactic or semantic parsing.
- Entity resolution is conservative candidate ranking/alias bookkeeping; it does not prove identity.
- Causal records are hypotheses/bookkeeping; the engine does not establish causation.
- `retrieveHybrid` is an optional contract path. No embedding/semantic provider is bundled, and the no-provider route is the lexical baseline.
- The legacy `ask()` facade still formats an evidence report through the V1 compatibility synthesis/formatter path. The output observed begins `OASE V1.1 EVIDENCE REPORT` even on dev.10.

## 5. Correctness defect reproduced

### 5.1 Stale derived index after identity/alias mutation

`OaseEngine.decideSameEntity` mutates graph identity/link state around `OaseEngine.java:380-384` without calling `rebuildKnowledgeIndex()`. `OaseEngine.registerEntityAlias` around line 362 follows the same no-rebuild pattern. `registerSource` does trigger a rebuild, which masks the issue in some interaction sequences.

Standalone reproducer used: `StaleIndexProbe2.java`.

Observed sequence:

1. Ingest two documents/acquisition assertions mentioning Acme and Beta.
2. Accept a `SAME_ENTITY_AS` identity link through `decideSameEntity`.
3. Query/expand from Acme.
4. Beta's assertion is still absent from graph-expanded retrieval because the derived index/adjacency view is stale.
5. Perform an unrelated operation that triggers `rebuildKnowledgeIndex()`.
6. The previously missing Beta assertion becomes visible.

This is a real consistency bug in an API intended to alter graph relationships. It is not just a documentation gap.

### 5.2 Partial clock injection

Ingestion and lifecycle paths can use an injected `Clock`, which supports deterministic transaction timestamps. Several source/evidence review paths (around `OaseEngine.java:439` and related methods) use `UUID.randomUUID()` and `Instant.now()` directly. Those operations are therefore not deterministic under the injected-clock contract.

## 6. Performance and scaling defect exposed by live corpus run

### 6.1 Algorithmic cause

`TemporalReasoner.assessConflicts` (`TemporalReasoner.java:55-82`) has a nested candidate × assertion loop. It adds every candidate/other pair to a `visitedPairs` `HashSet` at line 70 before most proposition compatibility checks. On code-like text, many assertions share blank/heuristic context, so the pair set becomes very large.

`CanonicalKnowledgeIngestor.addConflictEdges` (`CanonicalKnowledgeIngestor.java:242-244`) invokes conflict assessment for every initial ingestion unless there are no changed assertion IDs. `UnifiedGraphRetriever.retrieve` (`UnifiedGraphRetriever.java:115`) invokes the full conflict assessment again on every retrieval; the hybrid path does the same around line 367. There is no cached conflict summary in the retrieval path.

### 6.2 Live test setup

- Archive: `/sdcard/Download/deep_research_agent/`, 44 files in `dev/`, `v4/`, and `v5/`.
- Downloaded 36 non-environment/local files to a local directory; skipped 8 environment/gitignore-type files (`dev/env`, `dev/env_example.txt`, `dev/env.example-v4d.txt`, `dev/my_env-v4d.txt`, `dev/my-env-v4d.txt`, `dev/gitignore_example.txt`, `v4/my_env_v4e.txt`, `v5/env_example_v5.txt`). No credential values were printed or executed.
- The 36 selected files total **264,145 bytes / 7,172 lines**.
- Each file was passed as a `Document` with a stable text ID and `Instant.EPOCH` publication timestamp.
- Engine: OASE `v1.4.0-dev.10`, default factory/config (`RuleBasedKnowledgeExtractor`).

### 6.3 Full-corpus result

```
java -Xmx900m ... DeepResearchLive <36-file root> <output dir>
```

Failed during ingestion:

```
java.lang.OutOfMemoryError: Java heap space
  at java.base/java.util.HashMap.resize(...)
  at java.base/java.util.HashSet.add(...)
  at org.oase.temporal.TemporalReasoner.assessConflicts(TemporalReasoner.java:70)
  at org.oase.extraction.CanonicalKnowledgeIngestor.addConflictEdges(CanonicalKnowledgeIngestor.java:244)
  at org.oase.extraction.CanonicalKnowledgeIngestor.appendTo(CanonicalKnowledgeIngestor.java:235)
  at org.oase.extraction.CanonicalKnowledgeIngestor.ingest(CanonicalKnowledgeIngestor.java:54)
  at org.oase.OaseEngine.ingest(OaseEngine.java:95)
```

The failure occurred before graph counts could be printed. Larger heap could change the threshold, but the O(N²) pair-allocation behavior is confirmed by the stack trace and source.

### 6.4 Subset results

**4-file baseline subset** (the four files hardcoded in the supplied Stage 7.1 harness; 19,391 bytes / 566 lines):

| Metric | Value |
|---|---:|
| Documents | 4 |
| Evidence spans | 502 |
| Assertion candidates | 466 |
| Propositions | 193 |
| Entities | 185 |
| Events | 0 |
| Knowledge edges | 1,826 |
| Ingest time | ~1.95 s |

Per-document assertions: v4a 119, v3 118, config.py_v4 115, config.py 114. Retrieval and reports completed within the 150-second harness window.

**8-file subset** (66,245 bytes / 1,659 lines; added v01, v4b, v4c, v4/config.py-v4e, v5/dra_v5):

| Metric | Value |
|---|---:|
| Documents | 8 |
| Evidence spans | 1,449 |
| Assertion candidates | 1,347 |
| Propositions | 744 |
| Entities | 692 |
| Events | 3 |
| Knowledge edges | 5,377 |
| Ingest time | ~6.2 s |

Each `retrieveKnowledge` query took roughly 4.0–4.5 seconds. The complete query + multi-report harness hit the 150-second timeout after producing ingestion counts, query sections, and the evidence-summary section. This is consistent with the uncached full-graph conflict assessment repeated per retrieval/report call.

## 7. Live behavior when treating source code as text

These observations are from OASE dev.10 running on the Deep Research Agent files above.

### 7.1 Extraction treats code tokens as prose

The extractor creates factual assertions at confidence **0.320** for shebangs, encoding headers, imports, comments, and code fragments. Representative extracted assertions:

- `#!/usr/bin/env python3` → assertion; subject is the entire shebang, predicate and object blank
- `# -*- coding: utf-8 -*-` → assertion with malformed subject/object split
- `import os, gc, time` → assertion; subject `import os, gc,`, object `time`
- `from pathlib import Path` → assertion
- `def fetch_text(url: str) -> str:` → assertion
- `return out["choices"][0]["text"] # FIXED: Added [0] index` → assertion

At least 233 code-shaped assertion candidates were also noted by the authoring docs’ conservative check. The review confirms this behavior directly: the extractor does not parse Python AST structure, scope, imports, function calls, assignments, or change history. It preserves exact source text/offsets, which is useful for provenance, but the semantic labels attached to that text are heuristic and frequently malformed.

Events are also extracted from source/UI strings rather than actual runtime events. In the 8-file subset, the three events included:

- `COMPLETION`: `print(f"\n[yellow]👋 Research session ended by user[/yellow]")`
- `COMPLETION`: same string from the v4c file
- `RELEASE_OR_CREATION`: `print(f" • Source notes created: {len(source_notes)}")`

Those are code literals, not executed events. The event extractor cannot distinguish a string literal from an actual event report.

### 7.2 Retrieval returns snippets, not answers

Queries are lexical over assertion search text/document titles and graph expansion; they do not answer the interrogative.

Examples from the 4-file subset:

- Query: `How does the search agent call Tavily?` returned `return tav.search(query,max_results=k)["results"] if USE_TAVILY else list(DDGS().text(query,max_results=k))` as top evidence, then repeated related lines at lower relevance. This is useful source retrieval but not a synthesized answer.
- Query: `Why were fetch threads fixed in v4a?` returned 20 assertions from the v4a file at relevance **0.900**, including `Deep-research agent for Termux + llama.cpp...`, `from trafilatura import fetch_url, extract`, and the malformed fragment `out,s= [],0`. Document filename/title lexical matching dominates; the query does not retrieve the actual causal explanation selectively.
- Query: `How is the LLM model and API key configured?` returned environment/API-key boolean and client-construction code lines across files; `configured` was reported as a missing query term. It does not state a configuration procedure.
- Query: `How many model threads are configured?` returned lines involving `n_threads=MODEL_THREADS`, config accessors, and related code rather than resolving the old v3 computed thread value versus the v4a fixed `MODEL_THREADS = 4` / `PROC_THREADS = 2`. The relevant lines exist in the graph, but retrieval is a ranked list of code fragments.
- Query: `Why were model threads fixed?` returned multiple v4a lines at 0.900, including `MODEL_THREADS = 4 # Fixed: User specified 4 threads for models`, but also unrelated file-level matches. The comment text is retrieved; no reasoning over the change is performed.
- Query: `What does the compatibility checker do?` in the 8-file subset returned comments/docstrings containing “compatibility checker” plus graph-expanded fetch lines. It does not describe the checker’s behavior.
- In the 4-file subset, queries for `v4c`/`compatibility checker` returned zero evidence where the relevant files were not present; missing-information output correctly listed absent terms.

### 7.3 Reports are deterministic templates over extracted items

On the 4-file subset:

- `EVIDENCE_SUMMARY` with max findings 20 produced 20 findings = 10 unique source lines duplicated as `DIRECT_SOURCE_STATEMENT` + `NORMALIZED_ASSERTION`. The same code lines (e.g. `# LLM Configuration`, `return int(os.getenv(...))`) appeared twice with caveats on normalized copies. This is a template expansion, not synthesis.
- `MULTI_SOURCE_COMPARISON` produced 20 `NORMALIZED_ASSERTION` findings grouping identical repeated boilerplate/config/code lines across files. It does not establish semantic agreement or distinguish code structure from prose.
- `CHANGE_OVER_TIME` with no dated assertion pairs returned one `INFORMATION_GAP` finding: no comparable differently valued assertions with ordered bounded valid-time intervals. This conservative behavior is appropriate.
- `CHRONOLOGY` on the 4-file subset (zero events) also returned an `INFORMATION_GAP` finding. On the 8-file subset, chronology input is only the three UI-string-derived events, so chronology would be over code literals rather than real changes.
- `MISSING_INFORMATION` with terms absent from the 4-file subset returned a `GRAPH_DERIVED` information gap listing the missing terms and explicitly warning that missing indexed terms do not prove falsity/nonexistence. This is well-designed conservative behavior.
- `CONTRADICTION_AND_DISAGREEMENT` for query `model threads fetch` produced 10 findings, all `GRAPH_DERIVED_RELATIONSHIP` “Candidate disagreement: VALUE_CONFLICT”. The first observed findings compared unrelated model-path return expressions, such as embedding-model vs reranker-model `return self.model_directory / os.getenv(...)`, rather than the actual v3/v4a model-thread change. The heuristic subject/predicate/object split generated false conflict candidates.

### 7.4 Legacy `ask()` answer path

On the 4-file subset, `OaseEngine.ask("How does the search agent call Tavily?")` returned a **26,595-character** document beginning:

```
OASE V1.1 EVIDENCE REPORT
QUESTION
How does the search agent call Tavily?
EVIDENCE / CANDIDATE CLAIMS
1. return tav.search(query,max_results=k)["results"] if USE_TAVILY else list(DDGS().text(query,max_results=k))
Candidate claim: ...
Structured hint: ...
Qualifiers: {condition.if=USE_TAVILY else list(DDGS().text(query}
...
```

It repeats candidate code lines with legacy structured hints and evidence/relevance metadata. It is an evidence dump, not a concise answer or conclusion. The V1.1 formatter path remains the default `ask()` contract on dev.10.

### 7.5 Lifecycle/replacement behavior

The document lifecycle APIs behaved correctly on a v3 → v4a pair:

- First add: `ADDED`
- Exact same-content/add retry: `UNCHANGED`
- Changed-content add attempt: `REJECTED`
- Explicit `replaceDocument`: `REPLACED`
- History: revision 1 `SUPERSEDED`, revision 2 `CURRENT`
- Both physical documents remained in the underlying graph (`graphDocs = 2`)
- Default query/report visibility filters out superseded revisions; after replacement, old-only terms did not surface the old revision, while queries for v4a-specific text returned current lines
- A v4a query for `Removed verify=False` returned the v4a comment `# FIXED: Removed verify=False parameter that was causing errors` at relevance 1.000; query `User specified 4 threads` returned the v4a `MODEL_THREADS` line at 1.000

This lifecycle capability is the strongest working feature for source files that change over time. Its limits are also clear: the caller must manually declare which physical files are revisions of the same logical document; OASE does not infer file lineage, Git ancestry, diffs, or semantic change from filenames/similarity.

## 8. Documentation and reproducibility findings

### 8.1 The “34-file” sample claim is not reproduced by the bundled harness

`docs/SAMPLE-CORPUS-DEEP-RESEARCH-AGENT.md` states that the reviewable set used for a reproducible 34-file run contains 234,516 bytes / 6,410 lines and reports:

- 34 documents
- 5,508 evidence spans
- 4,891 assertion candidates
- 2,623 propositions
- 2,267 entities
- 43 events
- 21,080 edges

The shipped harness `OaseV14SampleCorpusStage71Harness.java` does not read 34 files. Its `SAMPLE_PATHS` list at lines 25–29 contains four paths:

1. `deep_research_agent/dev/deep_research_agent.py-v3_on_demand_models.txt`
2. `deep_research_agent/dev/deep_research_agent.py-v4a_fixed_fetch_threads.txt`
3. `deep_research_agent/dev/config.py`
4. `deep_research_agent/dev/config.py_v4.txt`

The harness filters the ZIP to `SAMPLE_PATHS.contains(entry.getName())` at lines 125–126, so it tests a four-file differential. The documented 34-file counts therefore cannot be reproduced from the shipped regression harness. The CHANGELOG acknowledges four-file differential runs and that 14-file/33-file runs exceeded the execution window, but the case-study document still labels the 34-file result “reproducible.” That is a documentation/provenance mismatch.

The current full-corpus attempt here could not reach the 34-file point because the 36-file non-env set exhausted memory during ingestion. This does not prove the documented 34-file numbers false; it demonstrates the documented run is neither supplied as a working harness nor reproducible under the constrained heap available in this review.

### 8.2 README claims vs implementation

The dev.10 README explicitly describes the project as a standalone dependency-free Java 17 knowledge-graph/evidence-retrieval engine and states:

- no LLM, neural runtime, embedding model, database server, Android layer, or network service is included;
- the bundled extractor is deterministic and dependency-free;
- semantic extraction is not included;
- real-provider paraphrase improvement validation remains open;
- reports are deterministic derived views, not model-generated conclusions;
- this is not a final V1.4 release.

Those boundaries match the implementation. The title/phrase “Algorithmic Synthesis Engine” is materially broader than what is implemented: there is no algorithm that synthesizes an answer or conclusion from evidence beyond retrieval, graph bookkeeping, conservative temporal calculations, and report templates. The built-in `ask()` path is legacy evidence-report formatting.

### 8.3 Test and evaluation validity caveats

- All 430 dev.10 tests pass, and tests were not found to fail or be skipped in the audited snapshots.
- However, many tests and evaluators live in production `src/main/java` (roughly 1,164 LOC plus fixtures) rather than test sources.
- Evaluation metrics (extraction precision/recall, retrieval Recall/MRR/nDCG, report task matches) are computed on tiny synthetic/hand-authored corpora created alongside the extractor/report code. They validate internal consistency and contracts, not general source-code or open-domain semantic quality.
- There is no code-understanding benchmark in OASE. The real Deep Research Agent corpus is treated as plain text, and the live run shows the expected failure modes for code semantics.

## 9. What works, what is limited, what does not

### Works substantively

- Compiles cleanly with no third-party runtime dependencies on JDK 17
- Exact source text preservation with validated offsets
- Canonical graph storage/loading and backward graph formats
- Explicit lexical/indexed retrieval and graph-expansion plumbing
- Conservative missing-information and unresolved-time behavior
- Deterministic structured report objects/renderers
- Explicit immutable document lifecycle (`add`, reject changed add, `replace`, history)
- Incremental update/index work appears wired and tested; earlier snapshots’ stale-index defect is limited to specific identity/alias mutations
- Fails conservatively when inputs are absent rather than inventing evidence in missing-information/change reports

### Limited/simplified

- Extraction is heuristic flat-text pattern matching; source code is not parsed semantically
- Code literals become claims/events; false entity/proposition/conflict candidates are common
- Retrieval is lexical plus bounded graph expansion; no bundled semantic retrieval
- Reports are templates over assertions/gaps, not synthesized explanations
- No automatic revision/lineage detection across separately ingested files; lifecycle requires caller declarations
- Causal hypotheses are bookkeeping only, not verified causality
- Scalability: O(N²) conflict-pair processing on ingest and each retrieval/report path

### Confirmed defects/gaps

1. `decideSameEntity` (and `registerEntityAlias`) mutate graph relation state without rebuilding the derived index; downstream expansion remains stale until another rebuild.
2. Full 36-file / 264 KB text corpus ingests out-of-memory at 900 MB heap in `TemporalReasoner.assessConflicts`; 8-file retrieval ~4 s/query due repeated full conflict assessment.
3. `ask()` returns legacy `OASE V1.1 EVIDENCE REPORT` dumps (26,595 chars for one query on four files), not a synthesized answer.
4. Several review paths bypass injected clock, reducing reproducibility.
5. The shipped sample-corpus harness tests 4 files, not the documented 34.

## 10. Determinations

### Relationship to CleanSynth

Confirmed separate: OASE is its own Java codebase/architecture and is not an expanded version of CleanSynth. No CleanSynth source was involved in this review.

### Does OASE do what it says?

- **As a standalone knowledge-graph/evidence-retrieval engine with deterministic templates and manual revision lifecycle:** broadly yes for small corpora; the core mechanics are implemented and tested, and the README is unusually explicit about missing models/semantic extraction.
- **As an “algorithmic synthesis” / answer engine / source-code comprehension tool:** no. It retrieves stored text fragments, aggregates graph relationships, reports gaps/templates, and records lifecycle state. It does not synthesize a conclusion, understand Python, infer software changes, or generate prose without an external provider; even the external provider contracts are only orchestration boundaries, not bundled semantic capability.
- **As a production-ready multi-version codebase-analysis engine:** not at present. The live test exposed O(N²) memory/time blowups, lexical false matches, false conflict candidates from code lines, and absence of semantic/version-lineage understanding.

The honest characterization is: a substantial, cleanly built Java prototype of a deterministic provenance/knowledge-graph evidence layer, with good conservative bookkeeping instincts and honest scoping in its README, but not yet a semantic synthesis engine and not yet a codebase-understanding engine.

## 11. Evidence index

- Build/test logs: per-snapshot logs under `/tmp/oase_analysis/builds/` (`OASE-v1.0.0.log` through `OASE-v1.4.0-dev.10.log`); compilations on OpenJDK 17.0.20.1.
- Stale-index reproducer: `/tmp/oase_analysis/StaleIndexProbe2.java`.
- Live run sources/logs:
  - `/tmp/oase_live/DeepResearchLive.java`
  - `/tmp/oase_live/full.log` (36-file OOM)
  - `/tmp/oase_live/4.log` (4-file run)
  - `/tmp/oase_live/8.log` (8-file run/timeouts)
  - `/tmp/oase_live/deeper.log` (additional query, conflict report, `ask()`, lifecycle behavior)
  - `/tmp/oase_live/DeeperProbe.java`
- Downloaded text-only source subset: `/tmp/dra/remote/deep_research_agent/` (36 non-env files; remote list in `/tmp/dra_files.txt`).
- OASE source references:
  - `synthesis-core/src/main/java/org/oase/OaseEngine.java` — `decideSameEntity` (~380–384), `registerEntityAlias` (~362), `ask()` (~298), clock-bypassing review paths (~439)
  - `synthesis-core/src/main/java/org/oase/temporal/TemporalReasoner.java:55-82` — conflict pair loop and `visitedPairs`
  - `synthesis-core/src/main/java/org/oase/extraction/CanonicalKnowledgeIngestor.java:235-244` — ingest-time conflict edge construction
  - `synthesis-core/src/main/java/org/oase/query/UnifiedGraphRetriever.java:115` — retrieval-time full conflict assessment
  - `synthesis-core/src/main/java/org/oase/query/UnifiedGraphRetriever.java:367` — hybrid retrieval-time conflict assessment
  - `synthesis-core/src/test/java/org/oase/OaseV14SampleCorpusStage71Harness.java:25-29, 111, 125-126` — four-file sample paths/filter
  - `docs/SAMPLE-CORPUS-DEEP-RESEARCH-AGENT.md` — 34-file claim and reported counts
  - `CHANGELOG.md` — per-dev-snapshot claims and acknowledged 14/33-file time limits

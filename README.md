# Mini-MAPPy

An LLM-powered assistant for model-based systems engineering (MBSE). It turns a
plain-English system description into INCOSE-conformant requirements and a
SysML block diagram, validating and repairing every LLM output before it is
shown.

**Demo video:** <https://youtu.be/kb3O7bzeyWg>

Full stack: React frontend, FastAPI backend, retrieval-augmented generation
over project documents, a deterministic rule engine with an LLM repair loop,
and per-call metering of tokens, latency, and cost. Runs on a local model
through [Ollama](https://ollama.com) by default, or on the Anthropic API through
the same pipeline.

---

## What it does

- **Chat-driven requirements drafting.** Describe a system in chat. The
  assistant retrieves from the project knowledge base, asks about whatever the
  documents do not settle, and drafts requirements you can keep and edit by
  hand.
- **Rule-checked output with targeted repair.** Every requirement is checked
  against ten INCOSE-derived writing rules. A failing requirement is re-prompted
  with the specific rules it broke, bounded at three attempts.
- **SysML block diagram generation** from the kept requirements, validated for
  referential integrity and rendered with React Flow.
- **Traceability.** The model proposes `satisfy` / `refine` / `verify` links; a
  human accepts them. The app computes uncovered requirements and orphan blocks.
- **Knowledge base (RAG).** Upload `.md` / `.txt` documents; they are chunked
  by heading, embedded locally, and retrieved alongside the model being built.
- **Evaluation harness.** A fixed six-prompt golden suite, a head-to-head model
  comparison, and an LLM-as-judge semantic review, all logged with token counts
  and cost.

---

## Architecture

```mermaid
flowchart LR
    UI["React + Vite SPA<br/>:5173"] -- HTTP/JSON --> API["FastAPI<br/>:8000"]
    API --> LLM["llm.py<br/>dispatch by model id"]
    LLM -- "llama3.1:8b, ..." --> OLL["Ollama (local)<br/>generation + embeddings"]
    LLM -- "claude-*" --> ANT["Anthropic API"]
    API --> RULES["rules.py<br/>validation + repair loop"]
    API --> RAG["rag.py / knowledge.py<br/>chunking, retrieval"]
    API --> DB[("SQLite<br/>data/mappy.db")]
```

Generation flow, shared by chat, requirements, and diagram routes:

1. **Retrieve** from two sources, the uploaded system documents and the MBSE
   model being built, so generation starts from project facts.
2. **Generate** with a provider-agnostic call. Both providers return the same
   result shape, so the rule engine, repair loop, and metrics do not care which
   model ran.
3. **Validate** lexically against the rule catalog (requirements) or for
   referential integrity (diagrams).
4. **Repair** by re-prompting with the specific violations, with a fixed
   retry budget so worst-case cost is bounded.
5. **Meter** tokens, latency, first-pass and final conformance, and cost.

Committing requirements or blocks to the model re-indexes them, so what the
tool generates becomes what it retrieves next.

### Tech stack

| Layer | Tools |
|---|---|
| Frontend | React 19, Vite 8, React Flow (`@xyflow/react`), oxlint |
| Backend | Python, FastAPI, Pydantic 2, uvicorn |
| LLMs | Ollama (`llama3.1:8b`), Anthropic SDK (Claude Haiku / Sonnet / Opus) |
| Retrieval | `nomic-embed-text` embeddings via Ollama, cosine similarity, lexical fallback |
| Storage | SQLite (single file, created on first run) |
| Testing | pytest (67 tests) |

---

## Quickstart

Requires Python 3.12+, Node 20.19+ (required by Vite 8), and
[Ollama](https://ollama.com).

```bash
ollama pull llama3.1:8b        # ~4.9 GB, generation
ollama pull nomic-embed-text   # ~274 MB, embeddings for retrieval
./scripts/dev.sh
```

On first run `dev.sh` creates the backend virtualenv and installs both
dependency sets, then starts the API and the dev server, waits until each
responds, and opens the app.

- App: <http://localhost:5173>
- Full-size diagram: <http://localhost:5173/diagram-view>
- API docs (OpenAPI): <http://localhost:8000/docs>

```bash
./scripts/dev.sh --no-open     # start without opening a browser
./scripts/reset.sh             # clear a demo run, keep the documents
./scripts/reset.sh --everything  # also drop documents and eval history
./scripts/stop.sh
tail -f /tmp/mappy-backend.log
```

**Hosted models (optional).** Copy `backend/.env.example` to `backend/.env` and
set `ANTHROPIC_API_KEY`. Claude models then appear in the model picker
alongside the local ones. Ollama is still needed for embeddings; without it,
retrieval falls back to keyword matching and the Knowledge tab says so.

<details>
<summary>Running the servers by hand</summary>

```bash
# terminal 1
cd backend
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000

# terminal 2, once the API answers on :8000
cd frontend
npm install
npm run dev
```

</details>

### Tests and lint

```bash
cd backend && source venv/bin/activate && pytest app/tests -q   # 67 tests
cd frontend && npx oxlint src/ && npx vite build
```

---

## Engineering details

### Rule engine and repair loop

An LLM asked for INCOSE-conformant requirements produces plausible prose that
quietly breaks the rules, which is why the pipeline is more than a single call.
`rules.py` implements eight requirement checks, a batch-level near-duplicate
detector, and one advisory. Each carries a stable id and the INCOSE quality
characteristic it serves:

| id | check | characteristic |
|---|---|---|
| MM-R01 | minimum length | Complete |
| MM-R02 | presence of "shall" | Conforming |
| MM-R03 | vague terms | Unambiguous |
| MM-R04 | unachievable absolutes | Feasible |
| MM-R05 | bare pronouns | Unambiguous |
| MM-R06 | escape clauses | Verifiable |
| MM-R07 | open-ended clauses | Complete |
| MM-R08 | superfluous phrases | Concise |
| MM-R09 | near-duplicate (batch level) | Unique |
| MM-R10 | unjustified human limit (advisory) | Necessary |

The ids are this project's own, not INCOSE rule numbers; `RULE_CATALOG` maps
each check to the INCOSE characteristic it serves. A violation carries the
offending text, so the repair prompt says exactly what to change rather than
"try again".

Diagrams get the same treatment with different rules: validation is
referential integrity, and repair re-prompts the whole graph because the
violations are graph properties, not node properties.

### Recovering from malformed output

A model that wraps its JSON in prose breaks the parser and loses the whole
batch, even when the content is fine. Two layers handle this: Ollama runs with
`format="json"`, and for the Anthropic API `_extract_json` strips markdown
fences and uses `raw_decode` to take the first complete value. If parsing
still fails, `_parse_with_recovery` asks again for the envelope alone, bounded
at two attempts and counted in the metrics.

### Flagging requirements that quietly exclude people

`MM-R10` flags a requirement that fixes a human capability (a lifting weight,
a reach, visual acuity, "unaided") without naming an anthropometric,
ergonomic, or accessibility standard. It is deliberately an advisory, not a
rule failure, and it never goes to the repair loop: a model told to fix an
exclusionary constraint will usually delete it, and silently dropping an
accessibility consideration is worse than stating one badly. That is a
judgement for a person, so `ADVISORY_RULES` is kept separate from `RULES`.

### Retrieval

Two knowledge sources, the system documents and the MBSE model, feed one
index. `rag.py` holds chunking and scoring with no database dependency (so it
is testable without one); `knowledge.py` wires it to storage and is the only
place that decides when the index is rewritten.

- **Heading-aware chunking.** Engineering documents are sectioned by concern,
  so a heading is a better boundary than a word count. Every chunk carries its
  document title and heading.
- **Model elements are chunked for how they get searched.** A requirement
  carries its stereotype and verify method; a block carries the interfaces it
  sits on.
- **Local embeddings:** `nomic-embed-text`, 768 dimensions, cosine similarity,
  top 6, similarity floor 0.30 to keep noise out of the prompt.
- **Lexical fallback.** If Ollama is unreachable, retrieval falls back to term
  overlap and the UI shows which method ran, so the app degrades instead of
  breaking.

### Traceability

The model proposes trace links; suggestions are validated against the real id
sets before display, so a hallucinated link is dropped, and nothing is written
until the engineer accepts it. The app then computes:

- **Uncovered requirements:** allocated to nothing that builds them. Only
  `satisfy` counts, since refining or verifying a requirement does not fulfil it.
- **Orphan blocks:** design elements that satisfy no stated requirement.

---

## Evaluation

Every generation records tokens in/out, LLM call count (including each repair
attempt), wall clock, items produced, first-pass conformance, and final
conformance. Cost is derived at read time from stored token counts, so
correcting a published rate reprices history.

**Golden suite.** Six fixed prompts (three requirements, three diagrams),
re-run on demand so a prompt or model change is compared on identical inputs.
Results from one run per provider:

| | `llama3.1:8b` (local) | `claude-haiku-4-5` (hosted) |
|---|---|---|
| Requirements produced | 11 | 32 |
| Diagram blocks | 22 | 30 |
| First-pass rate | 50% | 63% |
| Final success rate | 93% | 97% |
| Tokens | 17,487 | 38,418 |
| Wall clock | 290s | 136s |
| Cost | free | $0.0910 |

The repair loop closes most of the first-pass conformance gap for both models;
the local model is slower and produces less output.

**Head to head.** One prompt (a satellite ground station) run through each
model back to back, so the rows are directly comparable:

| Model | Requirements | First pass | Valid after repair | Latency | Cost |
|---|---|---|---|---|---|
| claude-haiku-4-5 | 12 | 17% | 100% | 30.5s | $0.0195 |
| llama3.1:8b | 1 | 0% | 100% | 16.4s | free |

**Semantic review.** The rule engine checks how a requirement is *written*. A
second model scores the same requirements on what a regex cannot see (whether
a requirement bundles several needs, or could actually be verified), and the
two signals are cross-tabulated.

**What the evals caught.** The first suite run exposed a silent failure manual
testing had missed: the parser assumed a JSON array, but the model sometimes
returned a single bare object, so two of three requirements prompts produced
nothing. The fix was four lines, verified by the same suite.

These are single runs on one machine, not benchmarks. [REPRODUCE.md](REPRODUCE.md)
maps every number to the command that produced it and says which figures
survive a re-run.

```bash
curl -X POST localhost:8000/evaluations/run-suite \
  -H 'Content-Type: application/json' -d '{"model":"llama3.1:8b"}'
```

---

## Project layout

```
backend/app/
  main.py        FastAPI app, health and model-list endpoints
  config.py      settings, model lists, retry budgets
  models.py      Pydantic schemas
  llm.py         provider dispatch (Ollama / Anthropic), JSON extraction
  prompts.py     prompt builders
  rules.py       requirement, diagram, and trace-link validation
  rag.py         chunking and scoring (no DB dependency)
  knowledge.py   index lifecycle
  evaluation.py  metrics, cost, semantic-review summaries
  storage.py     SQLite persistence
  routes/        chat, requirements, model elements, diagram, traces,
                 documents, evaluations
  seed_docs/     fictional sample documents for the knowledge base
  tests/
frontend/src/
  App.jsx, DiagramPage.jsx, api.js, components/
demo_documents/  an extra fictional document to upload during a demo
scripts/         dev.sh, reset.sh, stop.sh
```

All sample documents (the "Meridian" ground station) are fictional.

---

## Limitations

- **Conformance is not correctness.** The rule engine checks wording; the
  semantic reviewer is itself an LLM, non-deterministic and without visibility
  into the stakeholder need. Treat its scores as a prioritised reading list for
  a human, not a gate. A person still promotes each requirement into the model.
- **The rules are a starting set.** The 40-word minimum is a proxy for
  completeness rather than a literal INCOSE rule, and the term lists are one
  reading of the guidance. Duplicate detection is string similarity, so it
  misses paraphrases. `MM-R10` is a keyword heuristic.
- **Trace links are inferred** from overlapping wording, not from structure.
  Hallucinated ids are dropped, but a plausible link can still be wrong, which
  is why a person must accept each one.
- **No SysML interchange.** Output is application JSON, not XMI, so nothing
  round-trips into Cameo or Rhapsody.
- **Retrieval returns the nearest chunks, not necessarily correct ones.** The
  similarity floor and prompt instructions reduce this but do not eliminate
  it; every answer cites the passages it drew from so they can be checked.
- **Operational scope.** Documents must be UTF-8 text (`.txt`, `.md`); PDF and
  Word are rejected with a message. Local SQLite, single user, no auth.
- **Evaluation scale.** Results are single runs on a small prompt set; several
  prompts and runs per cell would be needed before treating them as a
  benchmark.

## Next steps

- Move rule term lists into configuration so they can be tuned without code
  edits.
- Repair common JSON formatting slips locally before spending an LLM call on
  recovery, and measure how often the retry actually saves a batch.
- Extend scope beyond requirements and blocks (relationship-gap detection,
  test case generation).
- SysML/XMI export and a parser for existing Cameo models.
- A hosted vector store and server database for multi-user use; persistence is
  isolated in `storage.py` to make that swap a one-module change.

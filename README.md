# RAG Forge

**Learn Advanced, Multimodal, Graph and Agentic RAG by building every piece yourself.**

You write a real Python library, `mylab`, one function at a time, guided by lessons, tests, hints and an
AI tutor. By the end, the same code answers questions about charts, scanned pages, cross-document
relationships and whole-corpus themes, on **any PDF you give it**.

```
34 units · 6 phases · ~260 tests · a sample corpus built to break naive RAG · works on any laptop
```

---

## 1. Setup (any laptop, once)

You need **Python 3.11+** and a free **Groq API key** ([console.groq.com/keys](https://console.groq.com/keys)).

```powershell
# Windows (PowerShell), inside this folder
python -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
copy .env.example .env          # then open .env and paste your GROQ_API_KEY
.\forge setup                   # downloads the local embedding/reranker/CLIP models (~700 MB, once)
.\forge doctor                  # checks everything - fix any ✗ it shows
```

```bash
# macOS / Linux
python3 -m venv .venv && .venv/bin/pip install -r requirements.txt
cp .env.example .env            # add your GROQ_API_KEY
./forge.sh setup && ./forge.sh doctor
```

After setup everything except the Groq calls runs locally. Copy the whole folder (including `models/`) to another
laptop and it works there too. Your progress lives in `.forge/` and your code in `workspace/`.

---

## 2. The daily loop

```
forge next          start the next unit: creates your exercise file and shows what to do
forge lesson        read the lesson in the terminal (nicer: open lesson.md in VS Code, Ctrl+Shift+V)
   ... write code in workspace/mylab/<module>.py ...
forge check         run the tests (read the failure messages: they tell you what is expected)
forge hint          next hint (they get more specific each time)
forge ask "..."     ask the AI tutor; it sees the lesson, YOUR code and your last test run
forge ask           conversation mode with the tutor
forge solution      the reference solution, only after you have tried (marks the unit "with solution")
forge run           see YOUR code working on real documents with real models
forge review        AI code review of your passing code vs the reference
forge status        progress map
```

Other commands: `forge start 2.3` (jump to a unit), `forge reset 2.3` (start a unit over; your old file is
backed up), `forge start 2.3 --guided` / `--solo` (force a difficulty), `forge selftest` (verify the course itself).

In PowerShell use `.\forge …`; on macOS/Linux use `./forge.sh …`.

---

## 3. Guided vs solo: the course adapts to you

Each exercise teaches one or more **concepts** (e.g. `top-k`, `rank-fusion`, `json-mode`).

- **guided**: the first time you meet a concept, your exercise file contains step-by-step comments:
  `# 1. ...`, `# 2. ...`, all the way to the answer's structure.
- **solo**: once you have passed a unit **without viewing its solution**, every later exercise built
  only on concepts you've mastered comes with just the spec (docstring). You already know this, so write it yourself.

So the course keeps asking you to re-apply what you learned (top-k in a vector store, RRF fusion inside query
rewriting, JSON validation in graders and routers) without holding your hand twice. Every exercise still has a
correct reference answer: `forge solution`, `forge review`, or `reference/mylab/`.

> Honesty note: the reference solutions are plain files in `reference/mylab/`. The course works because you
> choose not to open them early. `forge solution` records when you peeked, and those concepts stay "guided".

---

## 4. Course map

| phase | units | you build | the problem it solves |
|---|---|---|---|
| **0 Foundations** | 0.1–0.4 | LLM client (retries, JSON, cache, model fallback), embeddings, PDF loading, chunking | the building blocks |
| **1 Naive RAG** | 1.1–1.5 | vector store from scratch, Qdrant, cited prompts, first pipeline, **evaluation harness** | a measurable baseline |
| **2 Advanced RAG** | 2.1–2.7 | BM25, hybrid + RRF, reranking, query rewriting/HyDE, contextual & parent-child chunks, context engineering, ablation study | exact IDs, paraphrases, ranking quality |
| **3 Multimodal RAG** | 3.1–3.5 | layout parsing (headings, tables, images, scans), vision-model extraction & OCR, multimodal index, CLIP, answering with images | answers hidden in charts, diagrams, scanned pages |
| **4 Graph RAG** | 4.1–4.6 | LLM knowledge extraction, entity resolution, knowledge graph, local graph search, communities + global map-reduce, Graph RAG pipeline | multi-hop and whole-corpus questions |
| **5 Agentic RAG** | 5.1–5.5 | tool-calling loop, routers, self-correcting RAG (CRAG/Self-RAG), LangGraph state machine, conversational memory | adaptive, self-checking, multi-step systems |
| **6 Capstone** | 6.1–6.2 | embedding cache + tracing, a research-assistant agent over **any PDF** | production habits, everything combined |

Every lesson explains the idea, how industry does it (and which libraries/papers), *why* the tests expect what
they expect, and, from real runs, where the technique **didn't** help. Several lessons are built around honest
negative results; that is part of the craft.

---

## 5. The sample corpus (and your own PDFs)

`data/corpus/` holds 8 PDFs of a made-up company, *Vantoria Microgrids*, designed so that each RAG technique
has something real to fix: ligatures, headers/footers, two-column pages, tables split across pages, facts that
exist **only** in a pie chart or a diagram, a **scanned** memo with no text layer, incidents/suppliers/people that
link across documents, and distractor documents with look-alike codes (E204 vs C204).
`data/eval/golden.json` has 33 questions (text, table, visual, multi-hop, global, unanswerable) with evidence pages.
Regenerate with `python data/build_corpus.py`.

**Your own PDFs** work in every demo that takes `--pdf`, for example:

```
forge run 0.3 -- "C:/docs/report.pdf"                 # how cleanly does it load?
forge run 1.4 -- --pdf "C:/docs/report.pdf" -i        # naive RAG chat
forge run 3.5 -- --pdf "C:/docs/report.pdf" --q "What does the chart on page 3 show?"
forge run 6.2 -- --pdf a.pdf b.pdf --graph -i         # the capstone assistant
```

Good free PDFs to practise on: company annual reports / 10-K filings (tables, charts), arXiv papers such as
*Attention Is All You Need* (1706.03762), the RAG paper (2005.11401) and GraphRAG (2404.16130) (two-column
layouts, figures), and product manuals (diagrams, error-code tables).

---

## 6. Groq free tier, caching and models

- Models are set in `.env`: `GROQ_MODEL_FAST` (pipelines), `GROQ_MODEL_SMART` (tutor, judge),
  `GROQ_MODEL_VISION` (images). Groq retires models from time to time: **`forge doctor` checks them and lists what
  your key can use**. Just edit `.env`.
- Free tier limits are **per model**: ~8,000 tokens/minute (the client waits and retries automatically) and
  ~200,000 tokens/day. When a daily quota runs out the client **switches to `GROQ_FALLBACK_MODELS`** automatically.
- **Every LLM and vision call is cached** in `.cache/llm`, so re-running a demo costs nothing. First runs of the
  graph and vision demos make tens of calls and can take a few minutes; after that they are instant.
- Embeddings, reranking and CLIP run **locally** (ONNX, CPU only; no GPU needed). Groq offers no embedding API.

---

## 7. Folder layout

```
forge.cmd / forge.sh / forge.py    the command
ragforge/                          the course engine (stub generator, tests runner, tutor) - no need to touch
curriculum/<phase>/<unit>/         lesson.md · unit.toml (exercises, concepts, hints) · test_*.py · demo.py
workspace/mylab/                   YOUR code (created by forge next/start)
reference/mylab/                   reference solutions (also used by demos of units you have not started)
data/                              sample corpus, eval set, corpus generator
models/  .cache/  .forge/          local models · caches · your progress
```

Units you haven't started yet borrow the reference implementation, so every demo runs at any time. As soon
as you start a unit, your file is used.

---

## 8. Troubleshooting

| symptom | fix |
|---|---|
| `GROQ_API_KEY is missing` | put the key in `.env` (copy `.env.example`) |
| `model ... not found / decommissioned` | `forge doctor` → pick an available model → edit `.env` |
| `Rate limit ... per day (TPD)` and no fallback works | daily quotas reset; wait, or add another model to `GROQ_FALLBACK_MODELS` |
| `tool_use_failed` | the model wrote bad tool JSON; the client retries automatically. Rephrase if it persists |
| model download warnings about symlinks (Windows) | harmless; or enable Windows Developer Mode |
| a demo fails in a unit you are working on | run `forge check` first; `forge run --ref` runs the reference to compare |
| `forge` not found | run it from this folder: `.\forge …` (Windows) or `./forge.sh …` |

Everything you need to keep learning is in this folder. The tutor (`forge ask`) can answer questions about
any unit, using your own code as context.
#   R A G _ L e a r n i n g  
 
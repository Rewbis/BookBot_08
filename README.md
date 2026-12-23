# BookBot 08

**A human-in-the-loop AI writing assistant that takes a novel from a rough idea to a validated EPUB.**

BookBot breaks long-form fiction into four phases. Specialised AI agents (plotter, antagonist, drafter, enricher, critic, polisher, continuity checker) do the heavy lifting. The author approves every step and controls exactly what each agent can see. It runs locally as a FastAPI server with a vanilla-JS front end. It can switch at runtime between Claude (cloud) and a local Ollama model, and it works from a phone over Tailscale.

![Phase C: drafting, with the per-chapter pass pipeline and an editable final draft](docs/screenshots/phase_c_drafting.jpg)

---

## Why it exists

Asking a single chat window to "write a novel" goes wrong in predictable ways. It forgets earlier chapters. It contradicts itself. It drifts in tone. It costs more and more as the conversation grows. BookBot's answer is a pipeline built around a **curated context window**. The author decides which artefacts (premise, plot points, chapter skeletons, style guide, character voices) go into each call. Every agent reads the same, visible, token-counted context.

## Features

| Phase | What happens |
|---|---|
| **A: Concept** | Free-form "creative dump" → structured slots → plotter / antagonist / revision loop → continuity check → premise summary. Optional web research (Tavily) and a style guide derived from a sample of the author's own prose. |
| **B: Outlines** | Chapter cards you can reorder, insert and delete with undo. Each chapter has an intention, scene notes and an AI skeleton seeded by whatever the author has already written. |
| **C: Drafting** | Per chapter: draft → enrich → critic → polish → summary → continuity. The pass pills are clickable. The author can edit the final draft and re-run the critic on their own text. Downstream chapters are flagged stale when an earlier one changes. A bulk mode is available. |
| **D: Export** | Blurb and tagline, cover and per-chapter illustration prompts (each one toggleable), and EPUB / Markdown / text export with a companion file. Every EPUB is validated with **epubcheck**. |

Cross-cutting features:
- **Context budget:** live token count and cost estimate per call. A warning fires at an absolute token threshold (not a percentage of the window). Elements can be swapped for compressed alternatives.
- **Story state:** each chapter stores its continuity state, so later chapters are checked against what is actually true at that point in the book.
- **Clue scheduling:** planted clues carry "planted in" / "pays off in" chapters and are fed to the drafter and critic at the right moment. Agents never delete a clue; they mark it `blocked` with a reason.
- **Character voices with life stages:** voice profiles that change across chapter ranges.
- **Provider toggle:** ☁ Claude / ⚙ Local, persisted across restarts. The local path strips `<think>` reasoning traces.
- **Full audit trail:** every LLM call's input and output is logged as JSON.
- **Mobile layout:** tabs or a single long page, a resizable split and touch-friendly controls.

| Phase A: Concept | Phase B: Outlines |
|---|---|
| ![Phase A](docs/screenshots/phase_a_concept.jpg) | ![Phase B](docs/screenshots/phase_b_outlines.jpg) |

*Screenshots use an invented demo story.*

## Architecture

```
Browser (vanilla JS, no build step)
  ├─ Context panel: curated, draggable, toggleable elements + token/cost bar
  ├─ Phase A–D panels: each agent result has an explicit Approve → Context step
  └─ notify.js: wraps fetch, chimes when agents finish and human review is needed
        │  JSON over HTTP
        ▼
FastAPI (backend/main.py)
  ├─ routers/   project · llm · research · export · tokens · architecture
  ├─ services/  llm_provider ──► claude_service (AsyncAnthropic)
  │                         └─► ollama_service (local /api/chat + strip_thinking)
  │             tavily_service · token_service
  ├─ models/    Pydantic v2 schemas: BookProject, Chapter, ContextElement, PlantedClue, VoiceProfile
  └─ utils/     manuscript (ebooklib EPUB) · epub_validate · story_state · voices · llm_json · logger
        │
        ▼
Local disk: projects/*.json snapshots · logs/*.json per call · projects/<book>/export/
```

Design decisions worth calling out:
- **One provider switch for every agent.** Each agent calls `provider.generate()`. Swapping cloud and local models is a runtime toggle, not a code change. The context budget and cost model follow the active provider.
- **Only the human writes to the context.** Agents read `context_elements`; only Approve / Accept actions write to them. Nothing an agent produces reaches later prompts without the author's sign-off.
- **Plain dicts and JSON, no agent framework.** Prompts are visible and editable, and model output that must be JSON goes through one fence-tolerant parser.
- **Privacy by default.** Everything the author writes, feeds in or generates (snapshots, logs, notes, exports) is gitignored and stays on the author's machine. The repository holds code, docs and tests only. Test fixtures use invented names.
- **A self-documenting architecture.** `docs/architecture_matrix.yaml` maps which agent reads, creates or updates each schema field, and which model handles it, in every phase. The in-app **Architecture** tab renders it.

Full reference: [docs/BookBot_08_Roadmap_and_Instructions.md](docs/BookBot_08_Roadmap_and_Instructions.md).

## Tests

**131 automated tests (73 Python and 58 JavaScript). They run offline with no API keys.**

```powershell
.venv\Scripts\python.exe -m pytest -q   # backend (pytest)
pnpm install; pnpm check                # frontend (ESLint + Vitest in jsdom)
```

- **Backend (pytest):**
  - Snapshot save/load round trips, including legacy files.
  - The project API, via FastAPI's `TestClient` against a temporary directory.
  - Provider routing and its persistence across restarts.
  - Context-budget configuration and the fence-tolerant JSON parser.
  - Story-state normalisation and voice-stage selection.
  - Manuscript assembly: a real EPUB is written, read back and passed through a real **epubcheck** run.
  - The export API, including refusing path traversal.
- **Frontend (Vitest + jsdom):**
  - Each classic `<script>` module is evaluated in jsdom exactly as the browser loads it, with no bundler and no rewrite into ES modules.
  - Clue scheduling and stale-chapter propagation.
  - Shared-context assembly and compressed alternatives.
  - The notification debounce.
  - Export-panel gating, and the edit / approve flow.

## Running it

Requirements: Python (developed on 3.14), plus optionally Ollama (for local models), Java 21 (for epubcheck), and Node 24 with pnpm (dev tooling only).

```powershell
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
copy .env.example .env   # add ANTHROPIC_API_KEY; TAVILY_API_KEY is optional
.\start.bat              # serves http://localhost:8000
```

For local generation, pull a model and set `OLLAMA_MODEL` in `.env` (default `qwen3:14b`):

```powershell
ollama pull qwen3:14b
```

## Status

Phases A–D are built and in use. Planned next: embedding illustrations in the EPUB, DOCX export, and wider test coverage of the endpoints that call LLMs. See the roadmap section of the reference doc.

## Tech

Python · FastAPI · Pydantic v2 · Anthropic SDK (Claude Sonnet 5) · Ollama · Tavily · ebooklib · epubcheck · vanilla JS / HTML / CSS · pytest · Vitest · ESLint · pnpm · Tailscale

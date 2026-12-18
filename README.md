# atg-framework

> **Status: deprecated** (Nov 2026). Deprecated; do not build on this. Stopped.

**Prototype implementation of Atomic Task Graph (ATG) concepts** for building more robust, efficient LLM-based agents.

This is an **independent reimplementation** of ideas from the research literature. It is **not** an official release from the paper authors.

## Status: stopped 2026-11-08, negative result

Mark stopped the ATG finish work on 2026-11-08 at 4:21pm PT. Items 2 to 4 (ALFWorld reproduction, pfy-mentat planning with ATG, and the OQ-0016 / adapters work) are cancelled.

Item 1 ran six sessions on local models (`qwen2.5:14b` and `qwen3.6:35b`, 12-task suite):

- Graph validity is now mostly fine. The best arm scored 10/12. The best localized arm scored 9/12 (`qwen3.6:35b`, session 5).
- Localized repair never beat full replan on model calls while succeeding at least as often. In session 5, `qwen3.6:35b` scored localized 9/12 with 23 calls, replan 10/12 with 16 calls, and sequential 10/12 with 12 calls. `qwen2.5:14b` scored localized 5/12 with 23 calls, replan 8/12 with 18 calls, and sequential 8/12 with 12 calls.
- The paper's localized-repair advantage did not reproduce at this scale.

Write-up: commit `ae4891a`. Handoff: [`docs/ops/HANDOFF-atg-finish-1108.md`](docs/ops/HANDOFF-atg-finish-1108.md) (`31fda31`). OQ-0016 and OQ-0017 are closed as `wont-do`.

## Citation & attribution

Core design is based on:

> Yue Zhang, Sihan Chen, Ziwen Huang, Hanyun Cui, Kangye Ji, and Zhi Wang.  
> **Atomic Task Graph: A Unified Framework for Agentic Planning and Execution.**  
> arXiv:2607.01942 \[cs.AI\], 2026.  
> https://doi.org/10.48550/arXiv.2607.01942 · https://arxiv.org/abs/2607.01942

**Authors** (equal contribution: Sihan Chen, Ziwen Huang): Yue Zhang, Sihan Chen, Ziwen Huang, Hanyun Cui, Kangye Ji, Zhi Wang.  
**Affiliations:** South China University of Technology; Tsinghua Shenzhen International Graduate School, Tsinghua University.

Machine-readable and policy artifacts:

| Artifact | Purpose |
|----------|---------|
| [`CITATION.cff`](CITATION.cff) | GitHub / CFF preferred citation (paper + software) |
| [`docs/citations.bib`](docs/citations.bib) | BibTeX (`zhang2026atg`) |
| [`docs/ATTRIBUTION.md`](docs/ATTRIBUTION.md) | What ideas come from the paper, what this repo may claim, code comment norms |
| `/attribution` skill | Agent checklist so future implementation keeps credit intact |

BibTeX:

```bibtex
@article{zhang2026atg,
  title   = {Atomic Task Graph: A Unified Framework for Agentic Planning and Execution},
  author  = {Zhang, Yue and Chen, Sihan and Huang, Ziwen and Cui, Hanyun and Ji, Kangye and Wang, Zhi},
  journal = {arXiv preprint arXiv:2607.01942},
  year    = {2026},
  eprint  = {2607.01942},
  archivePrefix = {arXiv},
  primaryClass  = {cs.AI},
  doi     = {10.48550/arXiv.2607.01942},
  url     = {https://arxiv.org/abs/2607.01942}
}
```

This repository is the development tree for those ideas. The [Dolios catalog](https://github.com/themark-net/dolios) tracks the ATG entry in TOOLS.md for analysis, feasibility scoring, and distilled methodology.

**Current status (stopped 2026-11-08):** Mark recorded a negative result on the live localized-repair bar and cancelled items 2 to 4. See the Status section above. The MVP loop is still implemented and covered by unit tests: compile a task to a DAG, run independent tools together, and repair a failed region without re-running frozen nodes. An offline example prints a two-branch sum. A live Ollama path reads `ATG_MODEL` (default `qwen2.5:14b`, Decision 0023). On 2026-10-06 `--live --model qwen2.5:14b --only` exited 0 with two parallel waves and sink value 25. The 2026-10-05 failures for `llama3.1:8b`, an earlier 14B parent-id edge, and `gemma4:latest` stay on Decision 0017. Not production-ready. The software license is Apache-2.0 (previously MIT, Decision 0019).

The library runs without Grok. Start with [`docs/USING.md`](docs/USING.md) (newcomer, tool author, local model on nimo-class hardware, then adapters). Ordered next work is [`docs/NEXT.md`](docs/NEXT.md).

## Core Goals
- Reusable Python framework centered on explicit DAG-based task planning and execution.
- Support for dependency-driven parallelism and reuse of verified intermediate results.
- Localized failure detection and targeted repair using graph evolution history.
- Strong built-in testing, validation harnesses, and benchmarking tools from the start.
- Seamless integration points with popular local agent stacks.
- Focus on reliability and efficiency for complex agentic workflows, especially on smaller models and consumer hardware.

## High-Level Architecture

Binding detail is in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) and [`docs/DECISIONS.md`](docs/DECISIONS.md).

- `atg.types` / `atg.graph`: stdlib DAG and frozen Pydantic nodes (Decisions 0005, 0006, 0011). No NetworkX in core.
- `atg.history`: full graph snapshots (Decision 0009).
- `atg.tools`: OpenAI-style JSON schema plus a same-name callable (Decision 0007).
- `atg.validation`: acyclicity, `$ref` checks, and parent/subgraph interface checks.
- `atg.planner`, `atg.executor`, `atg.thought`, `atg.repair`: the compile / run / check / repair loop (Decisions 0011 to 0014).
- `atg.integrations`: one-way callables for LangGraph and DSPy. They do not import those packages (Decision 0016).
- `examples/toy_parallel.py`: offline by default. `--live` calls Ollama.
- `tests/`: unit tests do not call a model. The integration mark is off unless `ATG_RUN_INTEGRATION=1`.

## Documentation system

| Doc | Role |
|-----|------|
| [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) | Master design: goals, paper map, modernization of outdated paper stack, target layout |
| [`docs/DECISIONS.md`](docs/DECISIONS.md) | ADR log (choices + rejected paths) |
| [`docs/OPEN_QUESTIONS.md`](docs/OPEN_QUESTIONS.md) | Parked questions (OQ-NNNN) |
| [`docs/TODO.md`](docs/TODO.md) | Backlog and phase gates |
| [`docs/NEXT.md`](docs/NEXT.md) | Ordered next work |
| [`docs/USING.md`](docs/USING.md) | How to run and extend it, by skill level |
| [`docs/ATTRIBUTION.md`](docs/ATTRIBUTION.md) | Paper credit |
| [`docs/README.md`](docs/README.md) | Doc map |

Workflow: **ARCHITECTURE** → park unknowns in **OPEN_QUESTIONS** → bind choices in **DECISIONS** → execute via **TODO**.

## Quick Start

```bash
uv sync --extra dev
uv run pytest
uv run python examples/toy_parallel.py
```

The offline example compiles a two-branch sum with a scripted model and prints `mock total={'value': 25} waves=2 parallel=2`. A local Ollama run uses `ATG_MODEL` (default `qwen2.5:14b`, Decision 0023):

```bash
uv run python examples/toy_parallel.py --live
```

`pip install -e .` also works. The optional `llm` extra installs LiteLLM. The software license is Apache-2.0.

## Integration Notes

`OllamaClient` talks to a local Ollama daemon with the standard library. The `llm` extra installs LiteLLM. `atg.integrations` exposes one-way callables for LangGraph and DSPy and does not import those packages (Decision 0016). Step-by-step use is [`docs/USING.md`](docs/USING.md). Whether pfy-mentat should depend on this package is a later decision: [`docs/ops/pfy-mentat-handoff.md`](docs/ops/pfy-mentat-handoff.md).

## Links
- Paper (abs): https://arxiv.org/abs/2607.01942
- Paper (HTML): https://arxiv.org/html/2607.01942
- Paper (DOI): https://doi.org/10.48550/arXiv.2607.01942
- Attribution policy: [docs/ATTRIBUTION.md](docs/ATTRIBUTION.md)
- Cite this repo: [CITATION.cff](CITATION.cff) · [docs/citations.bib](docs/citations.bib)
- Analysis and tracking repo: https://github.com/themark-net/dolios (ATG section: feasibility ~75/100, distilled method, implementation guidance)
- Usage: [`docs/USING.md`](docs/USING.md) · Next work: [`docs/NEXT.md`](docs/NEXT.md) · X publishing plan: [`docs/ops/x-publishing-handoff.md`](docs/ops/x-publishing-handoff.md)

**License**: Apache-2.0 (`LICENSE`). The software license is separate from the paper’s arXiv license.

Contributions, experiments, and feedback welcome. This is our sandbox to turn the paper's promising architecture into tested, reusable code, with correct credit to Zhang et al. (2026).

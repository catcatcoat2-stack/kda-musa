# KDA dependency map

## Entrypoints and execution dependencies

| Path or entrypoint | Invoker and necessary input | Dependency and output |
| --- | --- | --- |
| `README.md`, `CLAUDE.md`, `docs/agent-flow.md`, `prompts/basic-flow.md` | An operator fills the task prompt and launches a coding agent with access to a task workspace. | The agent host provides file and shell operations. The reference flow also documents Claude Code skill registration and optional Humanize planning. The resulting plan and evidence live in the task workspace. [README.md:25–44](../README.md?plain=1#L25-L44), [README.md:57–95](../README.md?plain=1#L57-L95), [CLAUDE.md:13–33](../CLAUDE.md?plain=1#L13-L33), [prompts/basic-flow.md:16–37](../prompts/basic-flow.md?plain=1#L16-L37) |
| Task validation and evaluation commands | The agent invokes commands supplied by the task contract after edits. The task supplies the implementation, checker, data, target metric, and environment. | Build libraries, framework, and device are dependencies of the task. `benchmark.csv`, `candidates.jsonl`, `profile/`, and `runs/` or `outputs/` are evidence conventions. [docs/agent-flow.md:5–7](agent-flow.md?plain=1#L5-L7), [docs/agent-flow.md:23–50](agent-flow.md?plain=1#L23-L50) |
| KernelWiki queries | The agent or an engineer runs `scripts/query.py`, `get_page.py`, or `grep_wiki.py` in the pinned skill. | Local corpus files and the root resolver. PyYAML is required by `query.py` and `get_page.py`. `grep_wiki.py` uses the Python standard library. Outputs are paths, text, or frontmatter excerpts. [skills/KernelWiki/requirements.txt:1](../skills/KernelWiki/requirements.txt#L1), [skills/KernelWiki/scripts/query.py:16–24](../skills/KernelWiki/scripts/query.py#L16-L24), [skills/KernelWiki/scripts/get_page.py:13–20](../skills/KernelWiki/scripts/get_page.py#L13-L20), [skills/KernelWiki/scripts/grep_wiki.py:13–19](../skills/KernelWiki/scripts/grep_wiki.py#L13-L19) |
| KernelWiki maintenance | An engineer runs corpus validation or explicitly refreshes content. | Validation reads the local schema, tags, corpus, artifact manifests, claims, and ledgers. Index generation writes `queries/*.md`. PR ledger refresh and page ingestion are separate maintenance steps that use GitHub CLI and network data. [skills/KernelWiki/scripts/validate.py:1391–1493](../skills/KernelWiki/scripts/validate.py#L1391-L1493), [skills/KernelWiki/scripts/generate-indices.py:322–340](../skills/KernelWiki/scripts/generate-indices.py#L322-L340), [skills/KernelWiki/scripts/refresh_candidate_ledger.py:2–25](../skills/KernelWiki/scripts/refresh_candidate_ledger.py#L2-L25), [skills/KernelWiki/scripts/generate-pr-pages.py:72–99](../skills/KernelWiki/scripts/generate-pr-pages.py#L72-L99) |
| NCU capture | Agent or engineer runs `ncu` on a selected kernel launch with chosen inputs. | CUDA Toolkit and CUDA executable or runtime, Nsight Compute, NVIDIA device, compatible driver, and counter permissions. `nvcc -lineinfo` enables source attribution in the documented harness path. The capture emits `.ncu-rep`. [skills/ncu-report-skill/README.md:135–142](../skills/ncu-report-skill/README.md?plain=1#L135-L142), [skills/ncu-report-skill/reference/01-workflow.md:39–109](../skills/ncu-report-skill/reference/01-workflow.md?plain=1#L39-L109) |
| NCU parsing | The agent or engineer supplies a saved report and output run directory to the Python helpers. | The helpers import NVIDIA's `ncu_report` from the environment or a discovered CUDA/Nsight path. The installed binding must match Python. These scripts read captures into derived files. [skills/ncu-report-skill/helpers/ncu_utils.py:18–62](../skills/ncu-report-skill/helpers/ncu_utils.py#L18-L62), [skills/ncu-report-skill/helpers/README.md:35–66](../skills/ncu-report-skill/helpers/README.md?plain=1#L35-L66), [skills/ncu-report-skill/reference/09-common-issues.md:106–115](../skills/ncu-report-skill/reference/09-common-issues.md?plain=1#L106-L115) |
| Workload inspection and tensor loading | An engineer inspects a local flashinfer-trace data root or supplies safetensors to the profiling harness. | The workload CLI uses Python's standard library and reads definitions and workload JSONL. The small C++ reader loads dtype, shape, and payload bytes. Running the enclosing CUDA harness has its own dependencies. [skills/ncu-report-skill/helpers/list_flashinfer_workloads.py:2–54](../skills/ncu-report-skill/helpers/list_flashinfer_workloads.py#L2-L54), [skills/ncu-report-skill/helpers/safetensors_loader.h:31–74](../skills/ncu-report-skill/helpers/safetensors_loader.h#L31-L74), [skills/ncu-report-skill/helpers/harness_template.cu:20–34](../skills/ncu-report-skill/helpers/harness_template.cu#L20-L34) |
| `scripts/export_huggingface.py` | An operator supplies an already-selected candidate, a Python entrypoint, TOML release configuration, and output directory. | Python 3.11+ for `tomllib`. Real builds use `kernel-builder` and `setuptools`. The outputs are a builder project and a `torch-cuda` Hub tree. The `kernels` package and a compatible CUDA environment are used for downstream validation. [scripts/export_huggingface.py:6–18](../scripts/export_huggingface.py#L6-L18), [scripts/export_huggingface.py:205–219](../scripts/export_huggingface.py#L205-L219), [docs/huggingface-export.md:3–11](huggingface-export.md?plain=1#L3-L11), [docs/huggingface-export.md:52–81](huggingface-export.md?plain=1#L52-L81) |
| Community wishlist | Request metadata is filed via a PR to the `wishlist` branch. The template suggests a task harness or flashinfer-bench. | B200/B300 are the program's accepted targets at this pin. The KDA workflow and this submission program have separate entrypoints. [README.md:19–23](../README.md?plain=1#L19-L23), [.github/PULL_REQUEST_TEMPLATE/wishlist.md:6–26](../.github/PULL_REQUEST_TEMPLATE/wishlist.md?plain=1#L6-L26) |

## Script calls and artifacts

```mermaid
flowchart LR
    subgraph Wiki["KernelWiki"]
        Query["query.py"] --> Root["_wiki_root.py"]
        Page["get_page.py and grep_wiki.py"] --> Root
        Root --> Corpus["wiki, sources, and data"]
        Corpus -->|"Frontmatter"| Index["generate-indices.py"]
        Index --> Navigation["queries directory"]
        Corpus -->|"Pages and vocabulary"| Validate["validate.py"]
        Bundles["Artifacts and ingestion ledgers"] --> Validate
    end
    subgraph NCU["NCU skill"]
        Inputs["Workload and built harness"] --> Capture["ncu capture"]
        Capture --> Raw["Full and source .ncu-rep"]
        Raw --> Load["ncu_utils and ncu_report"]
        Load --> Helpers["Analysis, stall, and timeline CLIs"]
        Helpers --> Derived["Derived files under analysis"]
    end
    subgraph Export["Hugging Face export"]
        Candidate["Selected Python candidate and release TOML"] --> ExportCli["export_huggingface.py"]
        ExportCli --> Snapshot["Snapshot and import adaptation"]
        Snapshot --> Builder["kernel-builder and CUDA build"]
        Builder --> Hub["source and Hub trees"]
    end
```

The submodules are Git dependencies recorded by the parent, with their own CLI and license boundaries. In the KernelWiki panel, `_wiki_root.py` supplies a path and each CLI directly reads from the corpus. The NCU capture and parser CLIs exchange files. The exporter has no data dependency on a profile or a KernelWiki result. [README.md:46–55](../README.md?plain=1#L46-L55), [skills/KernelWiki/scripts/_wiki_root.py:31–67](../skills/KernelWiki/scripts/_wiki_root.py#L31-L67), [skills/KernelWiki/scripts/query.py:85–101](../skills/KernelWiki/scripts/query.py#L85-L101), [skills/ncu-report-skill/reference/01-workflow.md:90–132](../skills/ncu-report-skill/reference/01-workflow.md?plain=1#L90-L132), [scripts/export_huggingface.py:222–255](../scripts/export_huggingface.py#L222-L255).

## Interfaces added by KDA-MUSA

| Downstream consumer | Carries forward from KDA | Supplies for MUSA |
| --- | --- | --- |
| Backend and Evaluator | Task-defined correctness, timing, and evidence requirements [docs/agent-flow.md:23–50](agent-flow.md?plain=1#L23-L50) | Typed requests, device and tool context, a trusted evaluation path, and structured stage results. The backend isolates vendor compiler, launch, timing, profiler, and report APIs. |
| Knowledge retrieval and admission | Page IDs, frontmatter, sources, provenance, and local search [skills/KernelWiki/README.md:40–85](../skills/KernelWiki/README.md?plain=1#L40-L85) | A target-tagged overlay and a scoped compatibility check before results can enter candidate generation. The existing corpus is referenced by ID and revision. |
| Candidate Manager and Iteration Controller | The draft, plan, candidate log, benchmark log, and promotion conventions [docs/agent-flow.md:35–50](agent-flow.md?plain=1#L35-L50) | Immutable snapshots and authoritative writes, branch and global best references, reproducible attempts, and budget-aware scheduling. Human-readable logs can be generated from these records. |
| Profiling workflow | Per-run capture archive and reproducible interpretation [skills/ncu-report-skill/reference/07-report-template.md:23–55](../skills/ncu-report-skill/reference/07-report-template.md?plain=1#L23-L55) | A MUSA-native capture and parser path, normalized measurements with explicit units and availability, and hardware-specific diagnostics driven by verified metric semantics. |

The optional CUDA release path stays outside the optimizer's runtime dependency chain. Its snapshot-and-digest approach is a reference for candidate identity, while the candidate store must handle native source and evaluator provenance. [scripts/export_huggingface.py:70–90](../scripts/export_huggingface.py#L70-L90), [scripts/export_huggingface.py:244–274](../scripts/export_huggingface.py#L244-L274).

# KDA and KDA-MUSA architecture

## Upstream KDA workflow

```mermaid
flowchart TD
    Operator["Operator defines the task contract"] --> Agent["Coding agent in the task workspace"]
    Prompt["KDA starter prompt and workflow"] --> Agent
    Workspace["Task source, tests, baseline, and workloads"] --> Agent
    Agent <-->|"Optional search and source trace"| Wiki["KernelWiki"]
    Agent --> Draft["Draft and executable plan"]
    Draft --> Edit["One candidate edit"]
    Edit --> Validate{"Task validation passes?"}
    Validate -->|"Yes"| Measure["Task evaluation command when applicable"]
    Validate -->|"Failure"| Evidence["Record evidence and candidate parent"]
    Measure --> Evidence
    Agent -->|"Optional baseline or candidate profiling"| Ncu["NCU capture and analysis"]
    Ncu -->|"Diagnostic evidence"| Evidence
    Evidence --> Decide{"Apply the task promotion rule"}
    Decide -->|"Revise or try another"| Agent
    Decide -->|"Promote"| Selected["Selected implementation"]
    Decide -->|"Blocker"| Report["Record rejection or blocker"]
    Selected -->|"Optional CuTe-DSL release"| Export["Hugging Face export"]
```

The optimization loop is directed by the coding agent following the workflow and the filled-in prompt. Each task provides the commands that operate on its code and its evidence. KernelWiki and NCU are skill entry points that the agent invokes when relevant. The exporter has its own CLI after candidate selection. [README.md:64–77](../README.md?plain=1#L64-L77), [CLAUDE.md:13–33](../CLAUDE.md?plain=1#L13-L33), [docs/agent-flow.md:11–50](agent-flow.md?plain=1#L11-L50), [prompts/basic-flow.md:18–39](../prompts/basic-flow.md?plain=1#L18-L39), [docs/huggingface-export.md:3–11](huggingface-export.md?plain=1#L3-L11).

## KDA-MUSA target design

The M0 boundary is the task contract, candidate snapshot, backend requests, and evaluator results. M1 establishes backend contracts with the Mock Backend. M2–M5 build the downstream execution and search components shown here. The architecture preserves the upstream sequence of contract, plan, candidate, validation, evidence, and decision. [docs/agent-flow.md:11–46](agent-flow.md?plain=1#L11-L46).

```mermaid
flowchart TD
    Core["KDA Core workflow and task contract"] --> Agent["Optimization Agent"]
    Core --> Eval["Independent Evaluator"]
    Agent -->|"Search by problem and target"| KB["KernelWiki and MUSA evidence"]
    KB --> Gate["Hardware compatibility rules"]
    Backend["Hardware Backend Interface"] -->|"Device capabilities"| Gate
    Gate -->|"Eligible techniques"| Agent
    Gate -->|"Unknown or unresolved"| Probe["Isolated verification queue"]
    Probe -->|"Verification-only submission"| Manager
    Agent -->|"Source and experiment hypothesis"| Manager["Candidate Manager"]
    Manager -->|"Immutable candidate snapshot"| Eval
    Eval <-->|"Compile, run, benchmark, profile"| Backend
    Backend --> Nvidia["NVIDIA adapter"]
    Backend --> Musa["MUSA adapter"]
    Backend --> Mock["Mock Backend for CPU tests"]
    Eval --> Store["Evaluator-owned results and raw artifacts"]
    Store -->|"Scoped compatibility evidence and failures"| KB
    Store -->|"Correctness and performance verdicts"| Manager
    Store -->|"Measurements and diagnosis"| Agent
    Manager -->|"Branch history and best candidates"| Controller["Iteration Controller"]
    Controller -->|"Branch selection and budget"| Agent
```

| Responsibility | Upstream basis | KDA-MUSA design |
| --- | --- | --- |
| Core and task contract | Generic workflow and prompt [docs/agent-flow.md:5–33](agent-flow.md?plain=1#L5-L33) | A downstream machine-readable contract binds requirements, inputs, outputs, workload identities, timing protocol, and promotion criteria to a version. The agent reads a human-facing view of that contract. |
| Hardware Backend Interface | Task-supplied commands and optional NVIDIA skills [CLAUDE.md:17–33](../CLAUDE.md?plain=1#L17-L33) | Device detection and capability discovery, compiler and runtime execution, correctness execution, benchmark and profiler adapters, and versioned metric mapping. A future NVIDIA adapter can wrap existing NVIDIA tooling behind the same operation boundaries. M1 tests those boundaries with mock inputs and fixtures. |
| Independent Evaluator | Correctness followed by target-metric evidence [docs/agent-flow.md:15–20](agent-flow.md?plain=1#L15-L20) | The Evaluator owns run policy, reference outputs, measurements, and verdicts. It invokes the backend with approved inputs. The backend provides execution and measurements, and the Evaluator decides if they satisfy the contract. |
| Knowledge | Provenance, capability tags, and source links [skills/KernelWiki/README.md:69–93](../skills/KernelWiki/README.md?plain=1#L69-L93) | A MUSA overlay adds hardware requirements, compatibility decisions, and append-only validation history referenced by technique ID. Deterministic admission rules gate the agent's use of retrieved techniques. |
| Candidate Manager | File-based candidates and promotion evidence [docs/agent-flow.md:35–50](agent-flow.md?plain=1#L35-L50) | Store snapshots, lineage, attempt IDs, evidence links, and decisions. Maintain Global Best and Branch Best as references to validated snapshots. |
| Iteration Controller | Repeat and decide in the agent session [docs/agent-flow.md:11–21](agent-flow.md?plain=1#L11-L21) | Manage branch state, minimum exploration, dynamic budget, duplicate detection, early stopping, and pruning with recorded reasons. |

## Evaluator authority and evidence

- **Submission.** The agent writes candidate source and a hypothesis in its workspace. The Candidate Manager copies the submitted source into an immutable snapshot, records its content digest and parent, and supplies the Evaluator with a read-only reference. The evaluator-controlled contract, tests, baseline, datasets, and benchmarking code are versioned separately from candidate source.
- **Execution.** A dedicated evaluator identity owns tests, benchmark code, criteria, and final records. Run compilation and candidate execution in a restricted worker process or container with a read-only snapshot and a private scratch area. The evaluator's supervisor retains write access to final records and compares worker outputs against evaluator-owned cases. Keep the benchmark launcher and event timing code evaluator-owned. Test this boundary in M2 with OS-level denied writes and a timed-out worker before running real GPU tasks.
- **Order.** For a fixed candidate, task, workload, and target, check the build, launch, and correctness before taking benchmark measurements. Capture a profile when the task asks for one and the tool is available. Store the tool and device context, invocation and exit status, stage, artifact IDs, and observed or missing values. A required missing stage leaves promotion ineligible. A failure still yields a durable attempt record.
- **Comparison.** Use the same device and environment, workload, dtype, tolerance, warmup, repeats, synchronization, and timing scope for baseline and candidate. Record raw timing samples and units alongside the contract's primary statistic and acceptance threshold. Kernel-only and end-to-end timing have different scopes. Profiler evidence explains performance, while the benchmark supplies the promotion measurement.

This boundary lets the agent propose code quickly while a stable evaluator establishes whether the change works. The pinned workflow already requires externally defined task commands and evidence before promotion. M2 gives those requirements an execution identity, filesystem permissions, and testable outputs. [docs/agent-flow.md:5–7](agent-flow.md?plain=1#L5-L7), [docs/agent-flow.md:23–50](agent-flow.md?plain=1#L23-L50).

## Candidate lifecycle and search

- Store each submitted snapshot by content digest with parent ID, branch ID, hypothesis, and append-only experiment history. A work item and its retries have distinct attempt IDs. Duplicate content under the same contract and evaluation context can reuse evidence with a reference to the original attempt.
- An **Exploration Candidate** is a submitted trial. A **Rejected Candidate** retains its snapshot, result, and rejection reason. **Branch Best** and **Global Best** are pointers within the comparable task, target, and timing context. Promotion uses independent correctness and comparable performance. Ties retain the incumbent unless the contract defines a tie-breaker. If V1 is the current best, failed attempts append to history and the best pointer still resolves to V1.
- For M4, reserve a minimum exploration allocation for each active branch within the global caps. Divide the remaining initial allocation in proportion to estimated performance headroom. Recompute allocations using recent measured gains relative to each branch's own best, remaining headroom, attempts, cost per experiment, and uncertainty. Count GPU time, iterations, and tokens separately. A new branch can earn further trials through progress on its own baseline even below the global best.
- Pruning and early stopping apply to individual branches after their exploration floor or when a hard requirement rules out the branch. The controller ends the overall task when its contract is satisfied, all viable branches are exhausted, or a task-wide limit is reached. Parallel branches can generate independently. Use exclusive measurement windows per GPU to preserve comparability when experiments share hardware.

The phased engineering and hardware acceptance criteria are in [adaptation_roadmap.md](adaptation_roadmap.md). The compatibility and metric rules are in [hardware_coupling.md](hardware_coupling.md).

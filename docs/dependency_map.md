# KDA 依赖图

## 入口与运行依赖

| 路径或入口 | 调用方与必要输入 | 依赖与输出 |
| --- | --- | --- |
| `README.md`、`CLAUDE.md`、`docs/agent-flow.md`、`prompts/basic-flow.md` | 操作者填写任务提示词，并启动可访问任务工作区的编码智能体。 | 智能体宿主提供文件和命令行操作。参考工作流还介绍了 Claude Code 技能注册和可选的 Humanize 计划流程。计划与证据存放在任务工作区。[README.md:25–44](../README.md?plain=1#L25-L44)、[README.md:57–95](../README.md?plain=1#L57-L95)、[CLAUDE.md:13–33](../CLAUDE.md?plain=1#L13-L33)、[prompts/basic-flow.md:16–37](../prompts/basic-flow.md?plain=1#L16-L37) |
| 任务的验证与评估命令 | 每次编辑后，智能体调用任务契约提供的命令。任务提供实现、校验程序、数据、目标指标及环境。 | 构建库、框架和设备由任务决定。证据通常记录在 `benchmark.csv`、`candidates.jsonl`、`profile/` 及 `runs/` 或 `outputs/` 中。[docs/agent-flow.md:5–7](agent-flow.md?plain=1#L5-L7)、[docs/agent-flow.md:23–50](agent-flow.md?plain=1#L23-L50) |
| KernelWiki 查询 | 智能体或工程师运行固定版本技能中的 `scripts/query.py`、`get_page.py` 或 `grep_wiki.py`。 | 依赖本地语料文件和根目录解析器。`query.py` 与 `get_page.py` 需要 PyYAML，`grep_wiki.py` 使用 Python 标准库。输出路径、文本或页首元数据摘录。[skills/KernelWiki/requirements.txt:1](../skills/KernelWiki/requirements.txt#L1)、[skills/KernelWiki/scripts/query.py:16–24](../skills/KernelWiki/scripts/query.py#L16-L24)、[skills/KernelWiki/scripts/get_page.py:13–20](../skills/KernelWiki/scripts/get_page.py#L13-L20)、[skills/KernelWiki/scripts/grep_wiki.py:13–19](../skills/KernelWiki/scripts/grep_wiki.py#L13-L19) |
| KernelWiki 维护 | 工程师运行语料校验，或按需刷新内容。 | 校验读取本地模式、标签、语料、产物清单、声明及台账。索引生成写入 `queries/*.md`。拉取请求台账刷新和页面收录是独立的维护步骤，需要 GitHub 命令行工具和网络数据。[skills/KernelWiki/scripts/validate.py:1391–1493](../skills/KernelWiki/scripts/validate.py#L1391-L1493)、[skills/KernelWiki/scripts/generate-indices.py:322–340](../skills/KernelWiki/scripts/generate-indices.py#L322-L340)、[skills/KernelWiki/scripts/refresh_candidate_ledger.py:2–25](../skills/KernelWiki/scripts/refresh_candidate_ledger.py#L2-L25)、[skills/KernelWiki/scripts/generate-pr-pages.py:72–99](../skills/KernelWiki/scripts/generate-pr-pages.py#L72-L99) |
| NCU 采集 | 智能体或工程师选择输入和一次内核启动，通过 `ncu` 采集。 | 依赖 CUDA 工具包及 CUDA 可执行程序或运行时、Nsight Compute、NVIDIA 设备、兼容驱动和计数器权限。测试框架通过 `nvcc -lineinfo` 建立源码归因。采集输出 `.ncu-rep`。[skills/ncu-report-skill/README.md:135–142](../skills/ncu-report-skill/README.md?plain=1#L135-L142)、[skills/ncu-report-skill/reference/01-workflow.md:39–109](../skills/ncu-report-skill/reference/01-workflow.md?plain=1#L39-L109) |
| NCU 解析 | 智能体或工程师将已保存的报告和运行输出目录传给 Python 辅助工具。 | 工具从当前环境或探测到的 CUDA/Nsight 路径导入 NVIDIA 的 `ncu_report`，其绑定须与 Python 版本匹配。脚本读取原始采集报告并生成分析文件。[skills/ncu-report-skill/helpers/ncu_utils.py:18–62](../skills/ncu-report-skill/helpers/ncu_utils.py#L18-L62)、[skills/ncu-report-skill/helpers/README.md:35–66](../skills/ncu-report-skill/helpers/README.md?plain=1#L35-L66)、[skills/ncu-report-skill/reference/09-common-issues.md:106–115](../skills/ncu-report-skill/reference/09-common-issues.md?plain=1#L106-L115) |
| 工作负载检查与张量加载 | 工程师检查本地 flashinfer-trace 数据根目录，或为性能分析测试框架提供 safetensors 文件。 | 工作负载命令用 Python 标准库读取定义和工作负载 JSONL。小型 C++ 读取器加载数据类型、形状和数据字节。外层 CUDA 测试框架另有运行依赖。[skills/ncu-report-skill/helpers/list_flashinfer_workloads.py:2–54](../skills/ncu-report-skill/helpers/list_flashinfer_workloads.py#L2-L54)、[skills/ncu-report-skill/helpers/safetensors_loader.h:31–74](../skills/ncu-report-skill/helpers/safetensors_loader.h#L31-L74)、[skills/ncu-report-skill/helpers/harness_template.cu:20–34](../skills/ncu-report-skill/helpers/harness_template.cu#L20-L34) |
| `scripts/export_huggingface.py` | 操作者提供已经选定的候选、Python 入口、TOML 发布配置和输出目录。 | `tomllib` 需要 Python 3.11 或更高版本。实际构建使用 `kernel-builder` 和 `setuptools`。输出包括构建项目和 `torch-cuda` Hub 目录树。下游验证使用 `kernels` 包及兼容的 CUDA 环境。[scripts/export_huggingface.py:6–18](../scripts/export_huggingface.py#L6-L18)、[scripts/export_huggingface.py:205–219](../scripts/export_huggingface.py#L205-L219)、[docs/huggingface-export.md:3–11](huggingface-export.md?plain=1#L3-L11)、[docs/huggingface-export.md:52–81](huggingface-export.md?plain=1#L52-L81) |
| 社区需求清单 | 通过向 `wishlist` 分支提交拉取请求登记需求。模板建议使用任务测试框架或 flashinfer-bench。 | 固定版本的征集计划接受 B200/B300 目标。提交入口独立于 KDA 优化工作流。[README.md:19–23](../README.md?plain=1#L19-L23)、[.github/PULL_REQUEST_TEMPLATE/wishlist.md:6–26](../.github/PULL_REQUEST_TEMPLATE/wishlist.md?plain=1#L6-L26) |

## 脚本调用与产物

```mermaid
flowchart LR
    subgraph Wiki["KernelWiki"]
        Query["query.py"] --> Root["_wiki_root.py"]
        Page["get_page.py 和 grep_wiki.py"] --> Root
        Root --> Corpus["wiki、sources 和 data 目录"]
        Corpus -->|"页首元数据"| Index["generate-indices.py"]
        Index --> Navigation["queries 目录"]
        Corpus -->|"页面与词表"| Validate["validate.py"]
        Bundles["产物及收录台账"] --> Validate
    end
    subgraph NCU["NCU 技能"]
        Inputs["工作负载与编译后的测试框架"] --> Capture["ncu 采集"]
        Capture --> Raw["整体和源码级 .ncu-rep 报告"]
        Raw --> Load["ncu_utils 和 ncu_report"]
        Load --> Helpers["指标分析、停顿热点和时间线命令"]
        Helpers --> Derived["analysis 目录下的分析文件"]
    end
    subgraph Export["Hugging Face 导出"]
        Candidate["选定的 Python 候选和发布 TOML"] --> ExportCli["export_huggingface.py"]
        ExportCli --> Snapshot["源码快照与导入适配"]
        Snapshot --> Builder["kernel-builder 和 CUDA 构建"]
        Builder --> Hub["源码和 Hub 目录树"]
    end
```

主仓库通过 Git 记录子模块依赖，各子模块有自己的命令行入口与许可证范围。KernelWiki 中的 `_wiki_root.py` 提供根目录路径，各命令直接读取语料。NCU 的采集和解析命令通过文件交换数据。导出器的输入来自选定候选与发布配置。[README.md:46–55](../README.md?plain=1#L46-L55)、[skills/KernelWiki/scripts/_wiki_root.py:31–67](../skills/KernelWiki/scripts/_wiki_root.py#L31-L67)、[skills/KernelWiki/scripts/query.py:85–101](../skills/KernelWiki/scripts/query.py#L85-L101)、[skills/ncu-report-skill/reference/01-workflow.md:90–132](../skills/ncu-report-skill/reference/01-workflow.md?plain=1#L90-L132)、[scripts/export_huggingface.py:222–255](../scripts/export_huggingface.py#L222-L255)。

## 国产异构平台新增的接口

| 下游组件 | 沿用的 KDA 内容 | 多后端所需能力 |
| --- | --- | --- |
| 后端与评测器 | 任务定义的正确性、计时和证据要求。[docs/agent-flow.md:23–50](agent-flow.md?plain=1#L23-L50) | 有类型定义的请求、设备与工具信息、独立的可信评测以及结构化的阶段结果。后端封装厂商的编译、启动、计时、性能分析及报告接口。 |
| 知识检索与准入 | 页面 ID、页首元数据、来源、溯源信息和本地搜索。[skills/KernelWiki/README.md:40–85](../skills/KernelWiki/README.md?plain=1#L40-L85) | 添加带目标平台标签的知识扩展，检索结果进入候选生成前须通过有明确适用范围的兼容性检查。通过页面 ID 和版本引用已有语料。 |
| 候选管理器与迭代控制器 | 草稿、计划、候选日志、基准日志和晋升约定。[docs/agent-flow.md:35–50](agent-flow.md?plain=1#L35-L50) | 管理不可变快照和受控写入，维护分支及全局最佳引用，记录可复现的尝试并按预算调度。可从记录生成可读日志。 |
| 性能分析流程 | 每次运行独立归档，并提供可复查的解读。[skills/ncu-report-skill/reference/07-report-template.md:23–55](../skills/ncu-report-skill/reference/07-report-template.md?plain=1#L23-L55) | 按目标设备选择原生采集与解析工具，保存厂商指标及其语义。共用记录格式表达测量单位、范围、可用性和来源。MUSA 是首个验证对象。 |

可选的 CUDA 发布流程有独立的运行入口。候选管理可参考其快照和摘要机制识别内容，同时需要支持原生源码并记录评测来源。[scripts/export_huggingface.py:70–90](../scripts/export_huggingface.py#L70-L90)、[scripts/export_huggingface.py:244–274](../scripts/export_huggingface.py#L244-L274)。

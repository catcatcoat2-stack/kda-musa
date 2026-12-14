# KDA 源码分析

## 基线版本核验

| 仓库或引用 | M0 开始时的核验结果 |
| --- | --- |
| KDA | `feature/musa-backend` 和本地 `main` 均指向 `acdd79343c5e9d0c7cb96289f26fd3f1051ce785` |
| KDA 远程仓库 | `https://github.com/NVlabs/kda.git` |
| `skills/KernelWiki` | 子模块记录与检出的提交均为 `76d27b56f804e7e7295d4c570e1e5d7eef4b0a75` |
| `skills/ncu-report-skill` | 子模块记录与检出的提交均为 `d1887948c7d53690cfe6605f59c1329b8a1c6bb5` |
| 工作区 | 主仓库和两个已初始化的子模块均无未提交变更 |

使用 `git status --short --branch`、`git rev-parse HEAD main`、`git ls-tree HEAD skills/KernelWiki skills/ncu-report-skill` 和 `git submodule status --recursive` 核验这些引用。文中的源码行号对应上述版本，子模块地址见配置文件。[.gitmodules:1–6](../.gitmodules#L1-L6)

固定版本中的 KDA 以 Markdown 定义智能体工作流，仓库自带的 Python 命令行入口只有可选的 Hugging Face 导出器。编码智能体在独立的任务工作区内执行优化。实现、测试、数据集、计时脚本、验收标准和实验产物均由任务工作区管理。MUSA 适配可以复用这套工作流。[README.md:1–17](../README.md?plain=1#L1-L17)、[README.md:64–95](../README.md?plain=1#L64-L95)、[CLAUDE.md:3–25](../CLAUDE.md?plain=1#L3-L25)、[docs/agent-flow.md:3–21](agent-flow.md?plain=1#L3-L21)、[scripts/export_huggingface.py:295–325](../scripts/export_huggingface.py#L295-L325)。

## 一次任务如何执行

| 问题 | 固定上游版本的行为 | 源码依据 |
| --- | --- | --- |
| 1. 如何启动任务？ | 操作者创建或进入实现工作区，定义任务契约，在其中启动编码智能体会话，再提供填写好的启动提示词。README 给出了 Claude Code 技能安装方式。Humanize 可用于制定计划。 | [README.md:25–44](../README.md?plain=1#L25-L44)、[README.md:57–75](../README.md?plain=1#L57-L75)、[CLAUDE.md:27–33](../CLAUDE.md?plain=1#L27-L33) |
| 2. 智能体如何读取约束？ | 操作者在提示词中填写任务名称、目标、正确性标准、性能目标、允许采用的方案、验证与评估命令，以及候选晋升标准。任务契约还要求定义输入和输出，具体定义由任务提供。智能体在制定计划前阅读工作区源码、测试、文档和基线。 | [prompts/README.md:13–22](../prompts/README.md?plain=1#L13-L22)、[prompts/basic-flow.md:3–22](../prompts/basic-flow.md?plain=1#L3-L22)、[docs/agent-flow.md:23–33](agent-flow.md?plain=1#L23-L33) |
| 3. 智能体如何检索知识？ | 提示词要求智能体研究与任务相关的参考资料。配置 KernelWiki 后，智能体可按需运行查询、页面读取或正则搜索命令，沿引用追溯来源，也可直接阅读预生成的索引。 | [prompts/basic-flow.md:18–21](../prompts/basic-flow.md?plain=1#L18-L21)、[CLAUDE.md:27–33](../CLAUDE.md?plain=1#L27-L33)、[skills/KernelWiki/SKILL.md:32–94](../skills/KernelWiki/SKILL.md?plain=1#L32-L94) |
| 4. 智能体如何编辑代码？ | 智能体将基线、风险、按优先级排列的方向、命令和晋升所需证据写入 `docs/draft.md`，整理成可执行计划，再通过编码智能体宿主在工作区内逐个编辑候选方案。 | [prompts/basic-flow.md:18–39](../prompts/basic-flow.md?plain=1#L18-L39)、[docs/agent-flow.md:11–21](agent-flow.md?plain=1#L11-L21) |
| 5. 如何验证正确性？ | 任务提供验证命令、预期行为和容差。每次有实质性候选变更后，智能体先验证正确性，再测量目标指标。KDA-MUSA 的设计增加了独立评测的执行边界。[架构设计](architecture.md) | [prompts/basic-flow.md:9–14](../prompts/basic-flow.md?plain=1#L9-L14)、[prompts/basic-flow.md:23–26](../prompts/basic-flow.md?plain=1#L23-L26)、[docs/agent-flow.md:5–21](agent-flow.md?plain=1#L5-L21) |
| 6. 如何测量性能？ | 有目标指标时，智能体执行任务提供的评估命令，并将结果写入 `benchmark.csv` 或其他表格日志。需要诊断时，可通过独立的 NCU 采集与分析流程获得证据。 | [docs/agent-flow.md:18–19](agent-flow.md?plain=1#L18-L19)、[docs/agent-flow.md:31–46](agent-flow.md?plain=1#L31-L46)、[skills/ncu-report-skill/SKILL.md:22–38](../skills/ncu-report-skill/SKILL.md?plain=1#L22-L38) |
| 7. 如何决定下一轮？ | 智能体记录父候选、状态、证据和拒绝原因。候选满足契约且有证据表明目标指标改善或保持时，才可晋升。智能体可以修改或拒绝候选，并继续迭代，直到达到标准或明确遇到的阻碍。 | [docs/agent-flow.md:15–21](agent-flow.md?plain=1#L15-L21)、[docs/agent-flow.md:35–50](agent-flow.md?plain=1#L35-L50)、[prompts/basic-flow.md:30–39](../prompts/basic-flow.md?plain=1#L30-L39) |

第 8 至 10 个问题涉及 NVIDIA 依赖，以及复用、扩展和替换的决定。工作流与实现边界见架构文档，脚本与数据流见依赖图。[硬件依赖与适配](hardware_coupling.md)、[架构设计](architecture.md)、[依赖图](dependency_map.md)。

## KernelWiki 的检索与校验

该技能为智能体提供 NVIDIA Blackwell 和 Hopper 知识的检索方法。`sources/` 包含拉取请求、博客、文档和竞赛页面，`wiki/` 存放综合整理的内容，`queries/` 提供导航索引，`artifacts/` 保存固定版本的代码或补丁包。`candidates/` 记录上游**拉取请求收录**决定，包括纳入、暂缓和排除。内核实验历史由项目管理。[skills/KernelWiki/SKILL.md:8–30](../skills/KernelWiki/SKILL.md?plain=1#L8-L30)、[skills/KernelWiki/README.md:69–93](../skills/KernelWiki/README.md?plain=1#L69-L93)、[skills/KernelWiki/candidates/README.md:1–4](../skills/KernelWiki/candidates/README.md?plain=1#L1-L4)。

1. `query.py::main()` 调用 `load_all_pages()` 和 `filter_pages()`。前者通过 `_wiki_root.py` 解析根目录，遍历 `sources/` 和 `wiki/` 下的 Markdown 文件，解析 YAML 页首元数据并保留正文。后者按类型、标签、仓库、语言、架构、症状和可信度筛选，也可按源码产物筛选。可用 `BLACKWELL_WIKI_ROOT` 指定根目录，该目录须包含 `data/tags.yaml` 和 `wiki/`。[skills/KernelWiki/scripts/_wiki_root.py:22–67](../skills/KernelWiki/scripts/_wiki_root.py#L22-L67)、[skills/KernelWiki/scripts/query.py:67–111](../skills/KernelWiki/scripts/query.py#L67-L111)、[skills/KernelWiki/scripts/query.py:145–257](../skills/KernelWiki/scripts/query.py#L145-L257)。
2. `query.py::score_keyword_match()` 按 `data/aliases.yaml` 展开别名。每个关键词在标题中命中加 10 分，在元数据中命中加 5 分，按正文命中次数最多加 3 分，并取各别名中最高得分。`main()` 在关键词查询中剔除零分页面，先按得分降序、再按路径排序，输出路径或可读文本。这是本地关键词检索。`queries/` 中的导航索引也由页首元数据生成。[skills/KernelWiki/scripts/query.py:30–64](../skills/KernelWiki/scripts/query.py#L30-L64)、[skills/KernelWiki/scripts/query.py:114–142](../skills/KernelWiki/scripts/query.py#L114-L142)、[skills/KernelWiki/scripts/query.py:260–343](../skills/KernelWiki/scripts/query.py#L260-L343)、[skills/KernelWiki/scripts/generate-indices.py:42–65](../skills/KernelWiki/scripts/generate-indices.py#L42-L65)、[skills/KernelWiki/scripts/generate-indices.py:322–340](../skills/KernelWiki/scripts/generate-indices.py#L322-L340)。
3. `get_page.py::find_page()` 按页面 ID 或路径定位文档。`--follow-sources` 读取页面的 `sources` ID 并输出摘录。`--include-code` 根据页首元数据或产物布局定位产物包并显示本地文件。`grep_wiki.py` 支持对 Markdown 和指定扩展名的产物执行正则搜索。MUSA 适配可将页面 ID 和证据引用作为兼容性检查的输入。[skills/KernelWiki/scripts/get_page.py:23–51](../skills/KernelWiki/scripts/get_page.py#L23-L51)、[skills/KernelWiki/scripts/get_page.py:65–105](../skills/KernelWiki/scripts/get_page.py#L65-L105)、[skills/KernelWiki/scripts/get_page.py:129–218](../skills/KernelWiki/scripts/get_page.py#L129-L218)、[skills/KernelWiki/scripts/grep_wiki.py:22–75](../skills/KernelWiki/scripts/grep_wiki.py#L22-L75)、[skills/KernelWiki/scripts/grep_wiki.py:78–151](../skills/KernelWiki/scripts/grep_wiki.py#L78-L151)。
4. `validate.py::main()` 加载 `data/schemas.yaml` 和 `data/tags.yaml`，收集来源 ID，再校验页面、交叉引用、版本声明、台账和产物清单。模式定义了来源、硬件、技术、模式、内核、语言和迁移页面所需的字段。内核性能声明包含 `gpu`、`dtype`、`shape`、`metric`、`value` 和 `source_id`。标记为 `verified` 的页面须具有官方文档和上游代码证据。代码片段检查按已识别语言的代码围栏与词法特征匹配。校验通过表明语料符合这些一致性检查。[skills/KernelWiki/data/schemas.yaml:5–243](../skills/KernelWiki/data/schemas.yaml#L5-L243)、[skills/KernelWiki/data/schemas.yaml:245–281](../skills/KernelWiki/data/schemas.yaml#L245-L281)、[skills/KernelWiki/data/schemas.yaml:318–358](../skills/KernelWiki/data/schemas.yaml#L318-L358)、[skills/KernelWiki/scripts/validate.py:150–168](../skills/KernelWiki/scripts/validate.py#L150-L168)、[skills/KernelWiki/scripts/validate.py:349–413](../skills/KernelWiki/scripts/validate.py#L349-L413)、[skills/KernelWiki/scripts/validate.py:1391–1524](../skills/KernelWiki/scripts/validate.py#L1391-L1524)。

查询 `B200` 和 `UMMA` 时，别名会命中 NVIDIA 架构和指令标签。返回的 `hw-tcgen05-mma` 页面声明适用于 SM100/SM100a，并引用 NVIDIA 和 CUTLASS 证据。在这份语料中，查询 `mp_31` 返回空结果。这反映了语料覆盖范围。拟议的兼容性规则需要目标平台的证据才能判定技术是否可用。[skills/KernelWiki/data/aliases.yaml:5–10](../skills/KernelWiki/data/aliases.yaml#L5-L10)、[skills/KernelWiki/data/aliases.yaml:62–78](../skills/KernelWiki/data/aliases.yaml#L62-L78)、[skills/KernelWiki/wiki/hardware/tcgen05-mma.md:1–16](../skills/KernelWiki/wiki/hardware/tcgen05-mma.md?plain=1#L1-L16)。

## NCU 采集、解析与结果反馈

使用这项技能时，先确定内核、调度路径、工作负载和需要回答的性能问题。每次运行保存自己的测试框架、原始报告、分析产物和 Markdown 报告。智能体据此修改下一版候选时，需要能复现输入和构建过程。[skills/ncu-report-skill/SKILL.md:22–38](../skills/ncu-report-skill/SKILL.md?plain=1#L22-L38)、[skills/ncu-report-skill/reference/00-directory-layout.md:24–32](../skills/ncu-report-skill/reference/00-directory-layout.md?plain=1#L24-L32)、[skills/ncu-report-skill/reference/00-directory-layout.md:61–95](../skills/ncu-report-skill/reference/00-directory-layout.md?plain=1#L61-L95)、[skills/ncu-report-skill/reference/01-workflow.md:25–33](../skills/ncu-report-skill/reference/01-workflow.md?plain=1#L25-L33)。

| 步骤 | 代码或操作流程 | 源码依据 |
| --- | --- | --- |
| 选取输入 | `list_flashinfer_workloads.py` 读取 flashinfer-trace 定义和工作负载记录，按输入维度过滤或分组，并可根据 UUID 解析 safetensors 路径。`SafetensorsFile::load()` 通过 C++ 标准库读取元数据和张量字节。测试框架可使用这些字节，也可生成形状相同的输入。 | [skills/ncu-report-skill/helpers/list_flashinfer_workloads.py:42–81](../skills/ncu-report-skill/helpers/list_flashinfer_workloads.py#L42-L81)、[list_flashinfer_workloads.py:145–215](../skills/ncu-report-skill/helpers/list_flashinfer_workloads.py#L145-L215)、[helpers/safetensors_loader.h:26–74](../skills/ncu-report-skill/helpers/safetensors_loader.h#L26-L74)、[safetensors_loader.h:186–205](../skills/ncu-report-skill/helpers/safetensors_loader.h#L186-L205)、[reference/02-harness-guide.md:54–89](../skills/ncu-report-skill/reference/02-harness-guide.md?plain=1#L54-L89) |
| 编译和启动 | 复制 `harness_template.cu` 并补齐内核、内存分配、启动和清理的待实现部分，也可使用合适的已有可执行文件。模板采用 CUDA 类型和运行时调用。技能要求用 `nvcc` 编译并传入 `-lineinfo`。测试框架指南将正确性验证和计时循环安排为独立任务步骤。 | [skills/ncu-report-skill/helpers/harness_template.cu:8–62](../skills/ncu-report-skill/helpers/harness_template.cu#L8-L62)、[harness_template.cu:70–104](../skills/ncu-report-skill/helpers/harness_template.cu#L70-L104)、[harness_template.cu:122–178](../skills/ncu-report-skill/helpers/harness_template.cu#L122-L178)、[reference/02-harness-guide.md:17–50](../skills/ncu-report-skill/reference/02-harness-guide.md?plain=1#L17-L50)、[reference/01-workflow.md:73–86](../skills/ncu-report-skill/reference/01-workflow.md?plain=1#L73-L86) |
| 采集 | 操作者或智能体调用 `ncu`，先采集含性能监视器采样的整体报告，再启用 `SourceCounters` 采集源码级报告。示例通过内核过滤器和 `-c 1` 为每份报告捕获一次匹配的启动。命令行工具还可导入保存的报告，提取规则文本或 CSV。 | [skills/ncu-report-skill/reference/03-collection.md:23–99](../skills/ncu-report-skill/reference/03-collection.md?plain=1#L23-L99) |
| 加载与汇总 | `ncu_utils.load_report()` 导入 NVIDIA 的 `ncu_report`，打开 `.ncu-rep` 并选择编号为 0 的范围和操作。`safe()` 在指标不可用或读取出错时默认返回 `None`。`analyze_reports.collect()` 写入指标 JSON 和 `B200_KEY_METRICS` 摘要。采集了至少两个不同标签时，还会生成对照结果。完整指标转储会记录可获取的单位。 | [skills/ncu-report-skill/helpers/ncu_utils.py:18–78](../skills/ncu-report-skill/helpers/ncu_utils.py#L18-L78)、[ncu_utils.py:134–156](../skills/ncu-report-skill/helpers/ncu_utils.py#L134-L156)、[helpers/analyze_reports.py:34–104](../skills/ncu-report-skill/helpers/analyze_reports.py#L34-L104)、[reference/04-python-api.md:13–52](../skills/ncu-report-skill/reference/04-python-api.md?plain=1#L13-L52) |
| 定位停顿与时间规律 | `extract_stall_hotspots.py` 获取程序计数器（PC）的关联 ID，通过 `action.source_info(pc)` 将地址映射到源码行，并按行汇总和排序停顿采样。`plot_timeline.py` 读取各实例的性能监视器采样，生成字符图。缺少源码映射时使用 `('?', 0)`。 | [skills/ncu-report-skill/helpers/extract_stall_hotspots.py:50–129](../skills/ncu-report-skill/helpers/extract_stall_hotspots.py#L50-L129)、[helpers/plot_timeline.py:27–89](../skills/ncu-report-skill/helpers/plot_timeline.py#L27-L89)、[helpers/plot_timeline.py:106–126](../skills/ncu-report-skill/helpers/plot_timeline.py#L106-L126)、[reference/04-python-api.md:72–123](../skills/ncu-report-skill/reference/04-python-api.md?plain=1#L72-L123) |
| 诊断并制定计划 | 操作者或智能体分析占用率、启动配置、负载均衡、停顿、张量计算单元利用率、利用率时序和访存行为。诊断手册将观察信号关联到可能原因与修改假设。报告引用原始证据，注明配置、预估影响和复现步骤。驱动、工具版本、权限和采样缺口都会影响可获取的证据。 | [skills/ncu-report-skill/reference/01-workflow.md:136–163](../skills/ncu-report-skill/reference/01-workflow.md?plain=1#L136-L163)、[reference/05-analysis-dimensions.md:285–291](../skills/ncu-report-skill/reference/05-analysis-dimensions.md?plain=1#L285-L291)、[reference/06-diagnosis-playbook.md:9–19](../skills/ncu-report-skill/reference/06-diagnosis-playbook.md?plain=1#L9-L19)、[reference/07-report-template.md:107–155](../skills/ncu-report-skill/reference/07-report-template.md?plain=1#L107-L155)、[reference/08-b200-metric-names.md:205–232](../skills/ncu-report-skill/reference/08-b200-metric-names.md?plain=1#L205-L232)、[reference/09-common-issues.md:7–35](../skills/ncu-report-skill/reference/09-common-issues.md?plain=1#L7-L35)、[reference/09-common-issues.md:65–115](../skills/ncu-report-skill/reference/09-common-issues.md?plain=1#L65-L115) |

对照命令并排列出性能分析观测值，任务基准测试依据自己的计时协议测量晋升指标。分析工具的重放、源码归因和计数器缺失情况也应随诊断证据记录。[docs/agent-flow.md:18–20](agent-flow.md?plain=1#L18-L20)、[docs/agent-flow.md:31–50](agent-flow.md?plain=1#L31-L50)、[skills/ncu-report-skill/reference/03-collection.md:23–63](../skills/ncu-report-skill/reference/03-collection.md?plain=1#L23-L63)。

## Hugging Face 导出

`main()` 将候选目录和发布用 TOML 配置传给 `export_huggingface()`。`ExportConfig.read()` 校验 CUDA 计算能力和打包字段。`_snapshot_solution()` 将 Python 和 JSON 文件复制到暂存目录，并对路径和文件字节计算摘要。`_package_solution()` 通过 `_rewrite_imports()` 重写导出副本中的本地导入，暴露 `run` 和可选的 `prepare`。`_build()` 调用外部构建器，执行生成的 CUDA 构建命令并计算哈希。命令行生成软件包后，任务再验证并另行发布。暂存目录和最后的重命名操作可避免构建失败时留下不完整的导出目录。[scripts/export_huggingface.py:23–90](../scripts/export_huggingface.py#L23-L90)、[scripts/export_huggingface.py:104–219](../scripts/export_huggingface.py#L104-L219)、[scripts/export_huggingface.py:230–320](../scripts/export_huggingface.py#L230-L320)、[docs/huggingface-export.md:66–89](huggingface-export.md?plain=1#L66-L89)。

## M0 验证结果

| 检查项 | 实际结果 |
| --- | --- |
| `python -m pytest -q -rs -p no:cacheprovider tests/test_export_huggingface.py` | Python 3.12.13 环境中 **32 项通过，1 项跳过**。pytest 从临时目录加载。跳过的往返测试依赖 `kernel-builder` 可执行文件。这组测试在 CPU 上验证打包行为。[tests/test_export_huggingface.py:35–86](../tests/test_export_huggingface.py#L35-L86)、[tests/test_export_huggingface.py:293–314](../tests/test_export_huggingface.py#L293-L314)。 |
| `python skills/KernelWiki/scripts/validate.py` | 使用 PyYAML 6.0.4 校验了 **2,265 个页面**、**2,217 个来源 ID**、**89 个产物包**及 **6 份台账**，退出码为 0。 |
| KernelWiki 查询、页面读取和正则命令 | B200/UMMA 别名查询返回三个硬件页面。`hw-tcgen05-mma` 返回页首元数据并追溯了四个引用来源。正则冒烟测试找到了一个知识库页面。`mp_31` 硬件查询输出 `No matching pages.`。 |
| NCU 辅助工具入口与数据聚合 | 四个辅助命令均在已有的 `kda-cuda` Python 环境中输出帮助。测试用内存替身替换 `ncu_report.load_report`，通过三个分析命令验证了指标单位归档、关键指标缺失、PC 到源码行的聚合和时间序列输出。生成文件存放在临时目录。 |

从仓库根目录运行以下命令，可用已有的、装有 PyYAML 的 Python 环境复现只读数据检查。

```bash
python skills/KernelWiki/scripts/query.py --architecture B200 --tag UMMA --type hardware --compact
python skills/KernelWiki/scripts/get_page.py hw-tcgen05-mma --follow-sources
python skills/KernelWiki/scripts/grep_wiki.py alignment --only wiki --limit 1 --files-only
python skills/KernelWiki/scripts/query.py --architecture mp_31 --type hardware
python skills/KernelWiki/scripts/validate.py
```

## 固定版本的已知问题

- 父仓库说明发布时已清理相关内容，实际核验的子模块版本仍含带 `LicenseRef-NvidiaProprietary` 标识的产物。按 SPDX 标识检索 Git 跟踪文件，发现 CUTLASS 的 `key-files/` 中有 17 个匹配文件，另有 2 个匹配的 `diff.patch` 文件，其中包括已核查的 `PR-2750` 示例。固定版本的校验器通过了这份语料，结果反映的是其语料检查。MUSA 知识扩展应保留页面的来源引用，并排除这些产物。[README.md:42–55](../README.md?plain=1#L42-L55)、[THIRD_PARTY_NOTICES.md:76–92](../THIRD_PARTY_NOTICES.md?plain=1#L76-L92)、[skills/KernelWiki/artifacts/prs/cutlass/PR-2750/PROVENANCE.yaml:1–16](../skills/KernelWiki/artifacts/prs/cutlass/PR-2750/PROVENANCE.yaml#L1-L16)、[PR-2750/fp16_gemm_1.py:2](../skills/KernelWiki/artifacts/prs/cutlass/PR-2750/key-files/examples/python/CuTeDSL/blackwell/tutorial_gemm/fp16_gemm_1.py#L2)、[skills/KernelWiki/scripts/validate.py:1248–1351](../skills/KernelWiki/scripts/validate.py#L1248-L1351)。
- NCU 辅助工具选择第一个范围和第一个操作，调用方需要明确限定采集范围。拟议的性能分析接口将明确记录所选的内核启动和不可用的证据。[skills/ncu-report-skill/helpers/ncu_utils.py:54–78](../skills/ncu-report-skill/helpers/ncu_utils.py#L54-L78)、[skills/ncu-report-skill/reference/03-collection.md:187–196](../skills/ncu-report-skill/reference/03-collection.md?plain=1#L187-L196)。
- M0 检查了现有源码和离线测试用例。目标编译器与运行时行为、GPU 正确性验证、计时、计数器可用性和实际报告处理仍需目标环境的证据。下一步可在本地验证后端接口与模拟后端。[适配路线图](adaptation_roadmap.md)。

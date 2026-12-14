# 硬件依赖与 MUSA 适配

## KDA 基线的 NVIDIA 依赖

这份清单覆盖工作流入口、两个固定版本的技能，以及仓库自带的导出器。框架实现和针对工作负载的测试框架均通过任务契约接入。[docs/agent-flow.md:5–7](agent-flow.md?plain=1#L5-L7)、[docs/agent-flow.md:23–33](agent-flow.md?plain=1#L23-L33)。

| 范围 | NVIDIA 依赖 | MUSA 适配方式 |
| --- | --- | --- |
| 设备发现与编译器 | NCU 工作流依赖 `nvidia-smi`、`nvcc`、CUDA 工具包及驱动。示例以 `compute_100,code=sm_100` 为目标，使用 `-lineinfo` 关联源码，并通过 `cuobjdump` 获取内核名称。 | **替换**设备发现、架构选择、构建与二进制检查流程，采用目标版本的 MUSA 工具。根据目标环境确定架构。[skills/ncu-report-skill/reference/01-workflow.md:39–63](../skills/ncu-report-skill/reference/01-workflow.md?plain=1#L39-L63)、[reference/02-harness-guide.md:43–50](../skills/ncu-report-skill/reference/02-harness-guide.md?plain=1#L43-L50)、[reference/03-collection.md:7–18](../skills/ncu-report-skill/reference/03-collection.md?plain=1#L7-L18) |
| CUDA 测试框架及类型系统 | `harness_template.cu` 使用 CUDA 运行时、FP16 和 BF16 头文件及 `__nv_bfloat16`，提供 CUDA 错误处理、内存分配、启动、复制、同步和释放的代码框架。 | **替换**目标内核与测试框架在运行时适配器中的绑定。**复用**小型启动框架、形状匹配的输入和显式的调度路径选择。[skills/ncu-report-skill/helpers/harness_template.cu:8–67](../skills/ncu-report-skill/helpers/harness_template.cu#L8-L67)、[harness_template.cu:70–104](../skills/ncu-report-skill/helpers/harness_template.cu#L70-L104)、[harness_template.cu:122–178](../skills/ncu-report-skill/helpers/harness_template.cu#L122-L178) |
| 采集、报告格式和工具 | 涉及 `ncu`、采集分节与集合、重放、`.ncu-rep`、`ncu_report`、SASS 到源码映射、性能监视器采样、源码级计数器和 NCU 规则引擎。 | **替换**采集、解析、启动选择和分析绑定。**复用**原始产物归档、逐次保存运行证据，以及诊断方法。Moore Perf Compute 文档中的 `mcu` 和 `.mcu-rep` 可作为 M3 的工具评估对象。[skills/ncu-report-skill/SKILL.md:24–36](../skills/ncu-report-skill/SKILL.md?plain=1#L24-L36)、[reference/03-collection.md:23–99](../skills/ncu-report-skill/reference/03-collection.md?plain=1#L23-L99)、[helpers/ncu_utils.py:18–62](../skills/ncu-report-skill/helpers/ncu_utils.py#L18-L62)、[Moore Perf Compute 快速入门](https://docs.mthreads.com/mooreperf/mooreperf-doc-online/moore_perf_compute/quickstart/) |
| 指标名称与解读 | `B200_KEY_METRICS` 包含 `sm__`、`smsp__`、`l1tex__`、`lts__`、DRAM 等 NCU 指标系列。热点和时间线脚本硬编码了 `smsp__pcsamp_*` 和 `pmsampling:*`。即使在 NVIDIA 工具链内，B200 的部分指标也有不同的命名和语义。 | **替换**计数器映射、按 PC 或按样本分析的绑定、指标定义中的阈值及规则估算。**复用**负载均衡和访存行为等分析问题，并使用目标平台的证据。[skills/ncu-report-skill/helpers/ncu_utils.py:205–327](../skills/ncu-report-skill/helpers/ncu_utils.py#L205-L327)、[helpers/extract_stall_hotspots.py:29–47](../skills/ncu-report-skill/helpers/extract_stall_hotspots.py#L29-L47)、[helpers/plot_timeline.py:27–43](../skills/ncu-report-skill/helpers/plot_timeline.py#L27-L43)、[reference/08-b200-metric-names.md:13–26](../skills/ncu-report-skill/reference/08-b200-metric-names.md?plain=1#L13-L26)、[reference/08-b200-metric-names.md:227–232](../skills/ncu-report-skill/reference/08-b200-metric-names.md?plain=1#L227-L232) |
| 指令集、硬件特性和代码示例 | 语料和配套编程指南采用 NVIDIA SM 架构及 CUDA 特性。示例包括 PTX/SASS、`tcgen05`、`wgmma`、TMEM、TMA、CLC、双 SM 协作、PDL/GDC、`mbarrier`、矩阵加载与存储指令、NVFP4，以及 NVIDIA 专用的缓存与线程束分工实现。CuTe DSL、CUTLASS、CUDA C++ 和面向 Blackwell 的 Triton 示例以该技术栈为目标。 | 为分块、数据复用、向量化和双缓冲等通用技术**补充** MUSA 要求与证据。保留厂商专用片段、指令名称、内存假设和调优参数的原始适用范围。[skills/KernelWiki/SKILL.md:14–24](../skills/KernelWiki/SKILL.md?plain=1#L14-L24)、[skills/KernelWiki/data/tags.yaml:5–55](../skills/KernelWiki/data/tags.yaml#L5-L55)、[skills/KernelWiki/data/tags.yaml:76–84](../skills/KernelWiki/data/tags.yaml#L76-L84)、[skills/KernelWiki/wiki/techniques/vectorized-loads.md:15–48](../skills/KernelWiki/wiki/techniques/vectorized-loads.md?plain=1#L15-L48)、[skills/ncu-report-skill/blackwell-cuda-programming.md:42–77](../skills/ncu-report-skill/blackwell-cuda-programming.md?plain=1#L42-L77) |
| KernelWiki 词表与检索范围 | 架构词表以 SM 为基础，B200 和 Hopper 等别名映射到 SM 标签，版本声明登记指定了具体工具。`query.py` 按元数据过滤并输出排序后的文本结果。 | **扩展**知识接口，增加 MUSA 知识扩展和结构化兼容性结果。**复用**文档 ID、关键词检索与来源记录，并为每个结果保留来源的适用范围。[skills/KernelWiki/data/tags.yaml:5–29](../skills/KernelWiki/data/tags.yaml#L5-L29)、[skills/KernelWiki/data/aliases.yaml:62–78](../skills/KernelWiki/data/aliases.yaml#L62-L78)、[skills/KernelWiki/data/schemas.yaml:333–371](../skills/KernelWiki/data/schemas.yaml#L333-L371)、[skills/KernelWiki/scripts/query.py:178–191](../skills/KernelWiki/scripts/query.py#L178-L191)、[skills/KernelWiki/scripts/query.py:309–343](../skills/KernelWiki/scripts/query.py#L309-L343) |
| Hugging Face 导出器 | 使用 CUDA 计算能力格式、默认 `nvidia-cutlass-dsl`、`metadata-cuda.json`、`--backends=cuda`、CUDA 构建配置及 `torch-cuda` 包元数据。接受 Python 和 JSON 类型的候选源码。 | **作为 NVIDIA 发布途径保留。**候选产物可参考其快照与摘要设计。若未来需要发布 MUSA 软件包，另行确定发布格式和支持范围。[scripts/export_huggingface.py:23–66](../scripts/export_huggingface.py#L23-L66)、[scripts/export_huggingface.py:70–90](../scripts/export_huggingface.py#L70-L90)、[scripts/export_huggingface.py:205–219](../scripts/export_huggingface.py#L205-L219)、[scripts/export_huggingface.py:250–274](../scripts/export_huggingface.py#L250-L274)、[docs/huggingface-export.md:52–81](huggingface-export.md?plain=1#L52-L81) |
| 文档与仓库约定 | 社区需求模板针对 B200/B300。仓库根目录的忽略规则包含 `.ncu-rep` 和 `.nsys-rep` 文件模式。 | **沿用**上游提交规则与产物约定。在下游任务和后端文档中说明 MUSA 设备支持与运行产物格式。[README.md:19–23](../README.md?plain=1#L19-L23)、[.github/PULL_REQUEST_TEMPLATE/wishlist.md:21–26](../.github/PULL_REQUEST_TEMPLATE/wishlist.md?plain=1#L21-L26)、[.gitignore:1–7](../.gitignore#L1-L7) |

## 可复用内容与项目新增能力

- **直接复用。** 沿用任务和工作区的边界、先计划后编辑的迭代流程、先验证后测性能的顺序、候选的父级引用、书面晋升标准以及可复现的运行产物。上游文件还提供了通用的证据样例。[docs/agent-flow.md:5–50](agent-flow.md?plain=1#L5-L50)、[prompts/basic-flow.md:18–39](../prompts/basic-flow.md?plain=1#L18-L39)。
- **适配数据边界后复用。** 可离线搜索、追溯来源、选择工作负载形状、读取已知的张量格式和比较原始观测。FlashInfer 辅助工具面向特定数据集。轻量的 C++ 读取器提供数据字节，预期的数据类型及输入检查由调用方负责。[skills/ncu-report-skill/helpers/list_flashinfer_workloads.py:2–54](../skills/ncu-report-skill/helpers/list_flashinfer_workloads.py#L2-L54)、[helpers/safetensors_loader.h:26–74](../skills/ncu-report-skill/helpers/safetensors_loader.h#L26-L74)。
- **项目新增。** 建立后端契约和 MUSA 工具适配器、任务侧独立评测器、可信基准测试、兼容性与失败案例台账、历史快照，以及分支和预算控制。MUSA 证据与源码存放在知识扩展或任务工作区中，按版本引用上游。固定版本的产物差异见源码分析。[源码分析](source_analysis.md#固定版本的已知问题)。

## M3 拟采用的兼容性准入规则

检索用于发现可尝试的技术。确定性的兼容性规则按厂商、GPU 型号与架构、目标编译器、驱动和运行时版本、数据类型、输入形状与布局，以及指针对齐或指令支持等技术前提判定其适用性。

| `compatibility_status` | 处理方式 |
| --- | --- |
| `VERIFIED_COMPATIBLE` | 证据覆盖所请求的场景时准入。 |
| `VERIFIED_INCOMPATIBLE` | 在证据覆盖的范围内拒绝正式候选准入。 |
| `UNKNOWN` | 允许进行隔离验证，并保存独立的实验记录。该状态的准入资格仍待判定。 |
| `CONDITIONALLY_COMPATIBLE` | 只有文档记录的全部条件均满足时才准入。条件待定时转入验证，已知条件不满足时排除该范围内的候选。 |

例如，向量化加载可要求已验证的访问宽度、指针对齐和兼容的步幅。尾部形状可使用独立验证过的标量路径。这样，优化假设可以跨平台借鉴，具体实现及性能证据仍对应目标工作负载。上游示例使用内联 PTX 和 NVIDIA 对应的向量宽度。[skills/KernelWiki/wiki/techniques/vectorized-loads.md:19–48](../skills/KernelWiki/wiki/techniques/vectorized-loads.md?plain=1#L19-L48)。

独立存储 `validation_status`，记录每次尝试的实际构建、正确性、性能及可选的性能分析结果。独立存储 `exploration_status`，可取 `UNKNOWN`、`EXPLORATORY`、`PARTIALLY_VERIFIED`、`VERIFIED` 或 `DEPRECATED`。KernelWiki 的 `confidence` 仍用于原始页面的证据溯源。例如，经过验证的 SM100 `tcgen05` 页面提供 NVIDIA 的来源依据。MUSA 技术条目需要覆盖自身目标范围的证据。[skills/KernelWiki/wiki/hardware/tcgen05-mma.md:1–16](../skills/KernelWiki/wiki/hardware/tcgen05-mma.md?plain=1#L1-L16)、[skills/KernelWiki/scripts/validate.py:373–407](../skills/KernelWiki/scripts/validate.py#L373-L407)。

每次尝试追加一条记录，写入 GPU 厂商、型号、架构，相关工具版本（SDK、编译器、驱动、运行时和性能分析器），数据类型、形状和布局、技术、快照与契约 ID、编译结果、正确性结果、带单位和基线的性能结果、失败阶段和原因、日志及证据来源。重试时保留原始失败记录，并关联后续尝试。项目可据此判定问题是出在实现，还是硬件确实不支持该特性。

| 失败类别 | 所需证据 |
| --- | --- |
| `UNSUPPORTED_HARDWARE_FEATURE` | 目标平台的能力证据，或通过受支持的对照用例进行隔离探测并确认硬件原因。 |
| `IMPLEMENTATION_ERROR` | 候选源码或配置错误，如编译器报告了无效语法。将证据随候选保留。 |
| `PLATFORM_ADAPTATION_REQUIRED` | 目标工具链或接口不匹配，需要移植修改。将结论限定在受影响的实现和版本。 |
| `RUNTIME_CORRECTNESS_FAILURE` | 执行输出违反固定的正确性标准。记录具体用例和测得的误差。 |
| `PERFORMANCE_REGRESSION` | 候选已通过正确性验证，但按任务的计时与噪声处理策略测得的表现低于可比基线。 |

工具不可用、缺少计数器权限、超时及原因待查等情况应作为运行结果保留，并附上原始诊断。判定硬件不支持时须有覆盖相应范围的明确证据。

## M3 拟采用的指标映射

按工具、工具版本、设备范围和采集模式为每种映射进行版本管理。保留原始信号名称和值、单位、聚合方式、采集范围及产物引用。对照目标平台文档和报告校验语义及单位后，方可生成规范化指标。明确区分实测的零值、不可用、未采集、权限不足和解析错误。报告提供相关信息时，记录内核启动、采样窗口及源码位置映射的覆盖范围。上游的指标参考说明了为何名称相近的两个 NCU 指标可能采用活跃周期或总经过周期作为不同的分母。[skills/ncu-report-skill/reference/08-b200-metric-names.md:205–232](../skills/ncu-report-skill/reference/08-b200-metric-names.md?plain=1#L205-L232)。

首版 MUSA 计时契约可提供设备事件经过时间及测量范围。带宽、占用率、矩阵流水线利用率、停顿归因和时间序列都依赖相应的性能分析能力。文档中的事件计时接口提供了接入点。硬件计数器可否访问、暴露方式、单位和结果可比性仍需在目标设备上测量。[MUSA 运行时 API 参考](https://docs.mthreads.com/musa-sdk/version-5.1.0/libraries/core_api/runtime_api_reference/)、[Moore Perf Compute 快速入门](https://docs.mthreads.com/mooreperf/mooreperf-doc-online/moore_perf_compute/quickstart/)。

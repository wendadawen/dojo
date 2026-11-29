# 能参与论文投稿的体系结构与具身智能实习

核对日期为 2026-11-29，面向计划在 2027 年实习的在读学生。下表把论文在招聘原文中的位置写清楚：有的岗位要求实习生实现原型、完成实验并投稿，有的支持把优秀结果写成论文，也有团队只在招聘条件里提到某个会议。具体课题、作者分工和目标届次要在团队立项时确认。

## 芯片、推理运行时与训练系统

如果目标会议是 ISCA、MICRO、HPCA、ASPLOS 或 MLSys，最直接的国内企业证据来自理想。硬件架构岗把五个会议都列为投稿方向。网络互联岗点名 MLSys，还写明实习生如何验证方案、由谁指导投稿。

| 实习岗位 | 原型和实验做什么 | 招聘方对论文的表述与申请条件 |
| --- | --- | --- |
| 理想 · 大模型推理硬件架构，上海闵行 | 用架构仿真、HLS 或 RTL 探索设计空间，分析 Transformer/MoE 的计算、访存和通信开销 | 参与原型、评估和投稿，目标列有 ISCA、MICRO、HPCA、ASPLOS、MLSys。相关专业在读，未列毕业年份。[官网 A48275](https://www.lixiang.com/employ/detail/19597.html?jobCode=A48275&fromJob=1) |
| 理想 · 操作系统软件研发，上海闵行 | 给 NPU 固件或运行时做原型，研究算子调度、分级内存、KV Cache 或多模型并发，用性能剖析和对照实验定位瓶颈 | 明确参与推理或内存管理原型、实验评估和论文投稿，未指定会名。JD 写硕士及以上，未列毕业年份。[官网 A117803](https://www.lixiang.com/employ/detail/19601.html?jobCode=A117803&fromJob=1) |
| 理想 · 大模型分布式训练系统与网络互联，上海 | 优化 MoE 专家放置、All-to-All 或拓扑感知调度，用仿真或真实多机集群测通信效率、吞吐和端到端训练时间 | 在导师指导下写论文、完成顶会投稿。明确列 MLSys、SC、EuroSys、NeurIPS、OSDI。分布式训练、集合通信实践、拓扑和仿真经验三类条件满足一类即可。[官网 A77805](https://www.lixiang.com/employ/detail/18946.html?jobCode=A77805&fromJob=1) |
| 阿里巴巴 · AI 芯片前沿技术研究，北京／上海 | AI 辅助架构设计、片上网络、芯粒互联或近存计算，开发原型并面向芯片产品验证 | 工作内容直接列顶级期刊或会议论文，未指定会名。接受在读硕博，有硬件描述语言要求。[官网 199908540002](https://campus-talent.alibaba.com/campus/position/199908540002) |
| 阿里巴巴 · 面向大模型的先进 SoC 架构设计，北京／上海 | 为训练芯片比较 Chiplet、NoC 或三维堆叠方案，做部分架构实现和仿真，对照吞吐、延迟、功耗 | 职位描述明确同时发表技术论文。体系结构顶会经历另列在应聘优先条件中。接受在读硕博。[官网 199904020017](https://campus-talent.alibaba.com/campus/position/199904020017) |
| 阿里巴巴 · RISC-V CPU 微架构技术探索，上海 | 从智能体工作负载定位 CPU 瓶颈，用 gem5/QEMU 建模，验证微架构改动带来的端到端性能变化 | 职责包含推动团队的微架构创新成果发表在顶会，未指定会名。要求具备处理器与工作负载建模能力。[官网 199910020001](https://campus-talent.alibaba.com/campus/position/199910020001) |
| NVIDIA · AI Infrastructure and Frameworks Intern, Cosmos Lab，2027，北京／上海／深圳 | 把仿真或真机交互、推演、训练和评估接成实验流程，分析流水线、数据移动、吞吐和延迟 | 要求提交可测试代码、文档并交流实验结果，课题合适时参与研究论文。在读本硕博均可，训练、强化学习基础设施、仿真集成或推理基础设施有一项实践即可。[官网 JR2025559](https://nvidia.wd5.myworkdayjobs.com/en-US/NVIDIAExternalCareerSite/job/China-Beijing/AI-Infrastructure-and-Frameworks-Intern--Cosmos-Lab---2027_JR2025559) |

**阿里的毕业窗口影响投递顺序。** 上述三个芯片岗位的官网都限定预计毕业日为 **2027-11-01 至 2030-01-01**。例如，预计 2029 年 12 月毕业的人在窗口内，预计 2030 年 6 月毕业的人已超出上限。同公司的「智多星－EDA 大模型算法」虽然技术上很适合做 RTL 生成和综合评测的人，DAC、ICCAD、DATE、MLCAD 只列在应聘加分项。[芯片研究岗毕业时间](https://campus-talent.alibaba.com/campus/position/199908540002) · [EDA 岗原文](https://campus-talent.alibaba.com/campus/position/199910000004)

## 地平线、小鹏、蔚来的自研芯片实习

截至 2026-11-29，在这三家的公开招聘材料中，尚未找到同时要求实习生实现芯片架构原型、完成实验评估，并向 ISCA、MICRO、HPCA、ASPLOS 或 MLSys 中至少一个会议投稿的岗位。

| 公司 | 目前能做哪些实验 | 招聘原文如何提到会议 |
| --- | --- | --- |
| **地平线** | 「AI驱动的算子开发实习生」在北京、南京、上海，做 BPU 算子映射、数据流优化和 GPU/BPU 适配，用自动基准测试和回归验证优化效果。可用 Attention 或 MoE 做性能分析。岗位列出的产出包括算子和技术文档。[算法工具链部实习](https://wecruit.hotjob.cn/SU64819a4f2f9d2433ba8b043a/pb/posDetail.html?postId=69ce255db436fa56dc6e6ba1&postType=intern) | 北京「NPU架构与算子优化实习生」的存档在**任职要求**中点名 ISCA、MICRO、HPCA、ASPLOS，已有相关论文者优先，在读博士高年级优先。官网已显示关闭。另一条「模型推理平台实习生」在 GPU 集群上测吞吐和首 token 延迟，MLSys 出现在兴趣要求与既往成果加分项。[NPU 岗存档](https://www.mianshima.com/job/146/69b8bb6b10919a570b70bffc) · [官网状态](https://wecruit.hotjob.cn/SU64819a4f2f9d2433ba8b043a/pb/posDetail.html?postId=69b8bb6b10919a570b70bffc&postType=intern) · [推理平台岗](https://wecruit.hotjob.cn/SU64819a4f2f9d2433ba8b043a/pb/posDetail.html?postId=6ad1c007f0cfabf2b4f60c0d&postType=intern) |
| **小鹏** | 深圳「具身大模型量化与部署实习生」明确在**自研芯片**上部署 VLA，比较量化精度、推理性能，并在人形机器人上验证。接受在读硕博，每周至少 4 天、连续至少 4 个月，6 个月以上优先。正文未注明图灵芯片型号或微架构原型任务。[小鹏招聘](https://xiaopeng.jobs.feishu.cn/campus/position/7638968605111929098/detail) | 北京、上海的「AI编译器&模型优化实习生」曾让学生给自研 AI 芯片定制算子、做性能调优和代码生成工具。ISCA、MLSys 在**学术影响力加分项**中，指已有编译器或系统论文。该岗限 2027／2028 届，官网现已下线。[岗位存档](https://www.shushuqiuzhi.com/position/348268) · [官网状态](https://xiaopeng.jobs.feishu.cn/campus/position/7619232456092895542/detail) |
| **蔚来** | 上海日常实习「车控AI模型部署与性能优化」A223387，在车规计算平台上测端到端时延、抖动、带宽和吞吐，输出性能报告供芯片选型使用。接受在读博士，能实习 6 个月以上为加分项。岗位未注明属于神玑 NX9031 团队。[蔚来实习招聘](https://nio.jobs.feishu.cn/intern/position/7687894483307989289/detail) | 「GPGPU芯片架构师」A25251 的职责涵盖指令集、访存、计算单元及 PPA 权衡。ISCA、MICRO、HPCA、ASPLOS 在**既往发表加分项**中。招聘类别为 2027 届正式校招，面向应届博士。[蔚来芯片研发校招](https://nio.jobs.feishu.cn/campus/position/7675586449462626623/detail) |

### 哪些团队在做架构建模和原型验证

- 小鹏上海的「27 届暑期 AI 编译器开发实习生」曾明确让学生参与自研芯片架构设计和硅前、硅后的大模型测试。招聘存档标注 2026-09-01 截止，未列投稿安排。另一个「芯片架构培训生」确实用 C++ 建模、收集性能数据、定位瓶颈，官网标为正式校招。[暑期实习存档](https://www.deizao.net/m/index/shixixq/jobid/167910) · [架构培训生官网](https://xiaopeng.jobs.feishu.cn/campus/position/7658239820918425883/detail)
- 蔚来上海／合肥的「SoC性能架构与建模工程师」用周期精确模型或事务级模型分析 NPU、NoC、Cache 和 DDR 的瓶颈。深圳的「AI芯片验证工程师」做算子模型与 RTL 协同仿真、FPGA 原型验证和回归实验。两条均为全职社招，可以据此询问做性能建模或原型验证的团队是否开放 2027 年博士日常实习。[SoC 性能建模](https://nio.jobs.feishu.cn/index/position/7660093335193209097/detail) · [AI 芯片验证](https://nio.jobs.feishu.cn/index/position/7703816125872720170/detail)

## 以机器人或多模态实验为主的国内企业岗位

| 实习岗位 | 论文机会与实验内容 | 申请时留意 |
| --- | --- | --- |
| NVIDIA · Humanoid Robot Learning Intern, Isaac Loco-Manipulation，上海，2027 | 实习生主导一个应用研究课题，职责从想法、原型延伸到论文发表与软件开源。在仿真和物理机器人上验证全身操作或灵巧操作 | 接受在读硕博，要求机器人学习、仿真与真机经验。CoRL、RSS、ICRA、CVPR 等出现在既往发表记录的加分项，岗位没有锁定目标会议。[官网 JR2025542](https://nvidia.wd5.myworkdayjobs.com/en-US/NVIDIAExternalCareerSite/job/China-Shanghai/Humanoid-Robot-Learning-Intern--Isaac-Loco-Manipulation---2027_JR2025542) |
| 地平线 · 世界模型算法实习生，上海嘉定 | 构建、训练和评测具身世界模型，写论文并推进在 ICLR、CVPR、RSS、ICML 发表，用真机评估研究结果 | 地平线在实习僧发布的职位标注 **2027-01-05 截止**。正文希望每周至少 4 天、至少 6 个月，可部分远程。页首摘要另写每周 5 天、4 个月，排期请以团队答复为准。[招聘方职位原文](https://www.shixiseng.com/intern/inn_cxkjdcqsh3h6) |
| 理想 · 多模态算法，上海闵行 | 做视觉语言模型，在导师指导下设计验证实验，向视觉、机器学习或 AI 顶会投稿 | 目标按领域描述。CVPR、ICCV、AAAI、NeurIPS、ICML 出现在过往论文优先条件。适合有多模态感知实验、能熟练使用 PyTorch 的学生。[官网 A242082](https://www.lixiang.com/employ/detail/19595.html?jobCode=A242082&fromJob=1) |
| 小米 · 顶尖实习－具身大模型算法研究员，北京 | 从 VLA、具身视觉语言模型、智能体或世界模型中选方向，参与训练和实验，负责至少一个可发表或能上真机验证的子任务 | 论文和真机验证都是可能的项目产出。接受相关博士或有长期科研意愿的硕士，三维视觉也列在可接受的研究基础中。[小米招聘](https://xiaomi.jobs.f.mioffice.cn/internship/position/7666032765686942006/detail) |
| 智元 · 灵巧手具身算法助理研究员，上海 | 做模型训练、端侧部署和抓取成功率评测，团队支持优秀成果发表与开源 | 适合已有机器人训练或部署项目、希望接触真机的人。机器人或机器学习顶会既往发表属于加分项。[智元招聘](https://agirobot.jobs.feishu.cn/internrecruitment/position/7690406083856943402/detail) |

## 也可以联系的国内研究组

- **微软亚洲研究院系统组，北京／上海。** 研究方向包括下一代计算与网络软硬件架构。实习生与研究员合作做课题，并把研究写成科研论文。MICRO 是团队既往获奖会议。JD 发布于 2024 年，系统组招聘页仍设有中国在读生实习入口。要求导师同意、至少 3 个月，能全职超过 6 个月优先，联系时确认 2027 年的具体课题。[职位说明](https://www.microsoft.com/en-us/research/opportunity/research-intern-for-systems-research-group/) · [系统组实习入口](https://www.microsoft.com/en-us/research/group/systems-and-networking-research-group-asia/)
- **浙江大学 ZIP Lab，杭州／线上。** 长期招收科研实习生，招募页把 MLSys、OSDI、EuroSys 等列为目标会议。系统方向可做算子融合、低精度、数据布局、KV Cache 和推理调度。适合想在校准备一篇系统论文、能取得本校导师同意的学生。[实验室招募与课题](https://ziplab.co/uploads/zip-lab-poster-full.html)

## 可以赴美国实习时

| 岗位 | 原型、评估与论文预期 |
| --- | --- |
| NVIDIA · PhD Research Intern, AI Accelerator Design and VLSI，Santa Clara，2027 | 研究加速器、低精度电路或 AI 辅助芯片设计，参与原型测试芯片，明确计划发表并展示原创研究。相关在读博士，HLS 工具经验是加分项。[官网 JR2026584](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/PhD-Research-Intern--AI-Accelerator-Design-and-VLSI---2027_JR2026584-1) |
| NVIDIA · PhD Research Intern, Electronic Design Automation，Santa Clara，2027 | 用大模型、智能体或 GPU 加速芯片设计流程，开发 EDA 算法，岗位明确要求规划原创成果的发表和报告。要求有相关 EDA/AI 论文与实现经历。[官网 JR2026471](https://nvidia.wd5.myworkdayjobs.com/en-US/NVIDIAExternalCareerSite/job/PhD-Research-Intern--Electronic-Design-Automation---2027_JR2026471) |
| NVIDIA · PhD Research Intern, Architecture，Santa Clara／Westford／Seattle，2027 | 搭建模型、模拟器和原型来评估 GPU、内存和数据中心架构，论文属于可能的成果。ISCA、MICRO、ASPLOS、HPCA、MLSys 五个名字全部出现在应聘者既往研究或论文经历的加分项。[官网 JR2025395](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/PhD-Research-Intern--Architecture---2027_JR2025395) |
| Waymo · PhD Research, AV Planning，Mountain View，2027 暑期 | 实现和评测一套用大模型智能体迭代驾驶规划奖励函数的系统，分析策略失败和多目标权衡，再整理可供技术转移和潜在会议发表的结果。明确是博士暑期实习，需混合到岗，滚动收简历至招满。[Waymo 招聘](https://careers.withwaymo.com/jobs/2027-summer-intern-phd-research-av-planning-mountain-view-california-united-states) |
| 滴滴自动驾驶 · Scene Understanding and Planning，San Jose | 在行车日志和公开基准上训练、评估感知模型，做失败分析，再把原型接入规划系统。团队支持撰写有发表价值的结果。在读硕博，连续 3 至 6 个月全职到岗，起始日期可商议。[滴滴招聘](https://job-boards.greenhouse.io/didi/jobs/8299748) |

**和研究导师聊岗位时，问清三个具体问题。** 这个课题计划投哪一届会议、第一次完整实验预期在何时完成？实习生独立负责哪一个原型和哪组关键对照实验？团队怎样安排实习生署名、数据公开与投稿审批？这些答案决定了项目能否在自己的实习期限内写成论文。

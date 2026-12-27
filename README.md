<!-- 维护说明：内容随项目进展更新；统计类卡片待仓库与贡献数据充实后再加；公开场合只用 pub.kk。 -->

<div align="center">

<img src="assets/banner.svg" width="100%" alt="pub.kk — Software Engineering × Bioinformatics, UMAP cell clusters" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=17&pause=1100&color=2C9CBF&center=true&vCenter=true&width=760&lines=Single-cell+%26+Spatial+Transcriptomics;Cancer+Genomics+%C2%B7+Tumor+Microenvironment;Patient-level+statistics%2C+not+pseudo-replication;Every+minute+counts." alt="typing" />

<br/>

[![Email](https://img.shields.io/badge/Email-fangkangkang680%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:fangkangkang680@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-2427272221-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/2427272221)
[![Observatory](https://img.shields.io/badge/%E8%A7%82%E6%98%9F%E5%8F%B0-2427272221.github.io%2Fobservatory-6A5ACD?style=for-the-badge)](https://2427272221.github.io/observatory/)
![Focus](https://img.shields.io/badge/Focus-Biomedical%20Data%20Science-2C9CBF?style=for-the-badge)

[![fushiproj last commit](https://img.shields.io/github/last-commit/2427272221/fushiproj?style=flat-square&logo=github&label=fushiproj&color=6A5ACD)](https://github.com/2427272221/fushiproj)
[![fushiproj language](https://img.shields.io/github/languages/top/2427272221/fushiproj?style=flat-square&label=main%20language&color=3776AB)](https://github.com/2427272221/fushiproj)

**道阻且长，行则将至。**

[关于我](#-关于我--about-me) · [研究兴趣](#-研究兴趣--research-interests) · [精选项目](#-精选项目--featured-project) · [我能做什么](#️-我能做什么--what-i-do) · [技术栈](#-技术栈--tech-stack) · [路线图](#-路线图--roadmap)

</div>

<div align="center"><img src="assets/divider.svg" width="100%" alt="divider" /></div>

<h2 align="center">👋 关于我 · About Me</h2>

我是 **pub.kk**，中北大学**软件工程**本科在读（2022–2026），正在把软件工程的工程化思维带进**生物信息学**：关注癌症基因组学、单细胞与空间转录组，以及机器学习在生物医学数据中的应用。

我做分析的习惯是：先把数据处理成**可复现的流水线**，再用**患者层面**的统计下结论——96,699 个细胞不等于 96,699 个样本，伪重复是我最警惕的坑。弱信号降级、阴性结果如实报告、每个参数留决策记录，这是我认为一个项目「真做过」的证据。

除了生信，我也承接通用数据工作：数据清洗与质量检查、表格 / CSV / Excel 分析、统计检验、学术可视化与 Python 自动化。

| 🔭 当前专注 | 🌱 正在学习 | 🧭 下一步 | 📫 联系我 |
|:---:|:---:|:---:|:---:|
| 肺腺癌单细胞 + 空间转录组<br/>肿瘤微环境图谱 | 癌症基因组学<br/>空间组学方法 · 生物医学 ML | 图谱叙事打磨 · 观星台内容<br/>复试知识体系 | [fangkangkang680@gmail.com](mailto:fangkangkang680@gmail.com) |

```bash
$ whoami
pub.kk — software engineering × bioinformatics

$ cat focus.txt
single-cell RNA-seq · spatial transcriptomics · cancer genomics

$ ./run_pipeline.sh --data GSE131907 --stats patient-level
✓ QC 96,699 cells  ✓ Harmony + Leiden  ✓ CLR paired test  ✓ 7 robust changes

$ echo $MOTTO
Every minute counts.
```

<div align="center">

| 🧫 96,699 | 👥 16 位患者 | 🔬 26 → 16 | 📍 3,858 | ✅ 7 项 |
|:---:|:---:|:---:|:---:|:---:|
| 质控后细胞 | 10 对配对 | 簇 → 大类注释 | Visium spot | 稳健组成变化 |

</div>

<h2 align="center">🧬 研究兴趣 · Research Interests</h2>

| 方向 | 关心的问题 |
|---|---|
| **单细胞转录组** | 肿瘤微环境里哪些细胞状态真正发生了偏移？混合簇、稀有群如何识别与验证？ |
| **空间转录组** | 细胞在组织中的邻域关系是否支持通讯推断？TLS 等结构如何定位与分级？ |
| **癌症基因组学** | 突变谱与免疫构成之间有什么关联？变异功能如何用计算方法评估？ |
| **生物医学机器学习** | 蛋白质语言模型、图谱交互工具等计算方法如何服务于生物学问题？ |

<div align="center">

![scRNA-seq](https://img.shields.io/badge/scRNA--seq-2C9CBF?style=flat-square)
![Spatial](https://img.shields.io/badge/Spatial%20Transcriptomics-6A5ACD?style=flat-square)
![TME](https://img.shields.io/badge/Tumor%20Microenvironment-f7768e?style=flat-square)
![Harmony](https://img.shields.io/badge/Harmony-7aa2f7?style=flat-square)
![LIANA](https://img.shields.io/badge/LIANA-9ece6a?style=flat-square)
![CLR](https://img.shields.io/badge/CLR%20%2B%20BH-e0af68?style=flat-square)

</div>

<div align="center"><img src="assets/divider.svg" width="100%" alt="divider" /></div>

<h2 align="center">⭐ 精选项目 · Featured Project</h2>

### [fushiproj — 肺腺癌单细胞与空间转录组肿瘤微环境图谱](https://github.com/2427272221/fushiproj)

<div align="center">

<a href="https://github.com/2427272221/fushiproj">
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/pin/?username=2427272221&repo=fushiproj&theme=tokyonight&hide_border=true" />
<source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/pin/?username=2427272221&repo=fushiproj&theme=default&hide_border=true" />
<img src="https://github-readme-stats.vercel.app/api/pin/?username=2427272221&repo=fushiproj&theme=tokyonight&hide_border=true" alt="fushiproj repository card" />
</picture>
</a>

</div>

> 基于公开数据 **GSE131907** 与 **10x Visium** 肺癌切片，构建从质控、整合、聚类注释，到组成统计、亚群分析、拟时序、细胞通讯与空间定位的完整分析链路。核心问题：**肿瘤组织相对配对正常组织，免疫构成发生了什么可信的偏移？**

<div align="center">

![Cells](https://img.shields.io/badge/Cells-96%2C699-2C9CBF?style=flat-square)
![Patients](https://img.shields.io/badge/Patients-16%20%C2%B7%2010%20paired-2C9CBF?style=flat-square)
![Clusters](https://img.shields.io/badge/Clusters-26%20%E2%86%92%2016%20types-2C9CBF?style=flat-square)
![Spots](https://img.shields.io/badge/Visium%20Spots-3%2C858-2C9CBF?style=flat-square)
![Stack](https://img.shields.io/badge/Scanpy%20%2B%20Squidpy-Python-3776AB?style=flat-square&logo=python&logoColor=white)
[![Atlas Live](https://img.shields.io/badge/%E4%BA%A4%E4%BA%92%E5%9B%BE%E8%B0%B1-Live-9ece6a?style=flat-square)](https://2427272221.github.io/fushiproj/)

</div>

```mermaid
%%{init: {'theme':'dark','themeVariables':{'primaryColor':'#1a1b27','primaryTextColor':'#c0caf5','primaryBorderColor':'#2C9CBF','lineColor':'#7aa2f7'}}}%%
flowchart LR
    A["GSE131907<br/>100,217 cells"] --> B["QC<br/>96,699 retained"]
    B --> C["HVG 3,000 · PCA 30<br/>Harmony integration"]
    C --> D["Leiden clustering<br/>26 clusters"]
    D --> E["Annotation<br/>16 major types"]
    E --> F["Paired composition<br/>CLR + BH correction"]
    E --> G["T/NK subclustering<br/>pseudotime · LIANA"]
    E --> H["Visium deconvolution<br/>3,858 spots"]
    F --> I["7 robust changes"]
    G --> J["Treg ↑ · NK ↓"]
    H --> K["TLS candidate region"]
```

<div align="center">

<img src="https://raw.githubusercontent.com/2427272221/fushiproj/main/results/figures/06_annotation_umap.png" width="68%" alt="16 major cell types UMAP" />

<sub>16 大类注释 UMAP · 96,699 个细胞的真实图谱，不是示意图</sub>

</div>

#### 📊 关键数字

| 指标 | 结果 | 说明 |
|---|---|---|
| 样本 | 26 个样本 · 16 位患者 | 其中 10 对肿瘤–正常配对，统计以患者为单位 |
| 细胞 | 96,699 / 100,217 | 质控后保留，3,000 个高变基因，30 个主成分 + Harmony 整合 |
| 注释 | 26 簇 → 16 大类 | 与作者标签一致率 94.49%（主口径）/ 96.22%（清晰谱系口径） |
| 组成分析 | **7 项稳健变化** | 预先声明标准：主分析 q < 0.05 且三套敏感性分析方向一致 |
| 空间分析 | 3,858 spot · 142-spot 聚集区 | B 谱系最大聚集区，100 个 spot 检出 CD79A，作 TLS 候选区域 |

#### 🔍 核心发现

- **组成偏移**：肿瘤上皮、B 谱系（B/浆细胞合并）、Treg 相对占比升高；AT1、NK/细胞毒 T 混合簇、巨噬细胞、炎症单核细胞相对占比降低。所有「降低」均为相对构成降低，不宣称绝对数量减少；炎症单核方向与预设相反，如实披露。
- **T/NK 亚群**：原混合簇被干净拆分——76.10% 进入两个 NK 簇、11.15% 为细胞毒 T（含 γδ 成分）。淋巴细胞内部两个 NK 分支与细胞毒 T 均下降、Treg 上升，**10/10 位患者同向**；另发现带耗竭倾向的 Trm 样 CD8 升高，及一个 ILC 样稀有群候选。
- **拟时序（阴性结果）**：数据不支持单一的「效应 → 耗竭」轨迹，该轴更像细胞毒成熟梯度——不硬凑教科书故事。
- **细胞通讯**：LIANA 检出巨噬 → Treg 的 IL10、巨噬 → CD8 的 CXCL9/10–CXCR3 与 CD274–PDCD1、巨噬 → 内皮的 VEGF 等潜在互作表达证据；TGFB 与 CCL5–CCR5 未过表达门槛，同样报告。
- **三方同向复现**：独立队列 GSE154826（23 对，22/23 同向）与 TCGA-LUAD（509 例）均支持 Treg ↑ / NK·细胞毒 ↓ / B 谱系 ↑ 方向；bulk 签名不能拆分 NK 与细胞毒 T，三方一致支持方向，不等于因果。
- **空间定位**：B 谱系聚集区是空间层最扎实的发现；Treg–肿瘤上皮邻域相关在控制测序深度后降至 −0.005，**不支持**空间邻近结论。切片为肺鳞癌、参考为肺腺癌，空间部分定位为探索性分析。

<details>
<summary><b>🧪 方法严谨性（点开看我怎么防自己骗自己）</b></summary>

<br/>

- **患者是样本量**：所有组成统计在患者层面做配对检验，不拿细胞数刷显著性
- **组成数据用 CLR**：占比此消彼长，直接比比例会把「被稀释」误读为「真减少」
- **多重检验校正**：16 个大类同时检验，报 BH 校正后的 q 值而非裸 p 值
- **标准预先声明**：稳健性门槛在看结果之前定好，三套敏感性分析方向一致才进结论
- **参数留决策记录**：PC 数、聚类分辨率等选择按粒度与稳定性论证，不按「哪个 q 值最好看」选
- **阴性结果进报告**：拟时序、TGFB 通讯、Treg 空间邻近三处阴性均完整保留与讨论

</details>

#### 🗺️ 项目阶段

| 阶段 | 内容 | 状态 |
|---|---|:---:|
| 数据与质控 | GSE131907 获取、验证、QC | ✅ |
| 整合与聚类 | HVG、PCA、Harmony、Leiden 26 簇 | ✅ |
| 细胞注释 | 16 大类映射、双分母一致率 | ✅ |
| 组成统计 | 患者配对 CLR、7 项稳健变化 | ✅ |
| 亚群与状态 | T/NK 亚聚类、CD8 拟时序 | ✅ |
| 细胞通讯 | LIANA 潜在互作筛选 | ✅ |
| 空间分析 | Visium 解卷积、TLS 候选区 | ✅ |
| 整合报告 | 全链路结论与边界汇总（任务 12） | ✅ |
| 跨队列复现 | GSE154826 23 对 + TCGA-LUAD 509 例三方同向 | ✅ |
| 交互图谱 UI | [五幕证据叙事 + 四视图探索器，已上线](https://2427272221.github.io/fushiproj/) | ✅ |
| 基础模型 | Geneformer 嵌入基准（任务 19） | ✅ |

#### 🧭 仓库导航

| 入口 | 看什么 |
|---|---|
| [📓 notebooks](https://github.com/2427272221/fushiproj/tree/main/notebooks) | 按任务编号的分析记录：质控、整合、聚类、注释、亚群、拟时序、通讯、空间 |
| [📝 notes](https://github.com/2427272221/fushiproj/tree/main/notes) | 参数决策记录与各阶段定版报告——为什么选这个分辨率、为什么报阴性 |
| [📊 results](https://github.com/2427272221/fushiproj/tree/main/results) | 图件与汇总表，结论数字可逐项回查 |
| [⚙️ scripts](https://github.com/2427272221/fushiproj/tree/main/scripts) | 环境验证与独立复算脚本 |

<div align="center"><img src="assets/divider.svg" width="100%" alt="divider" /></div>

<h2 align="center">🗂️ 项目矩阵 · Projects</h2>

<div align="center"><img src="assets/constellation.svg" width="100%" alt="Three projects as a constellation" /></div>

> 三条线，一个人：**研究**把证据做扎实，**造物**把想法做成世界，**工程**把系统做到实时。

<div align="center">
<a href="https://github.com/2427272221/fushiproj"><img src="https://github-readme-stats.vercel.app/api/pin/?username=2427272221&repo=fushiproj&theme=tokyonight&hide_border=true" alt="fushiproj" /></a>
<a href="https://github.com/2427272221/observatory"><img src="https://github-readme-stats.vercel.app/api/pin/?username=2427272221&repo=observatory&theme=tokyonight&hide_border=true" alt="observatory" /></a>
<a href="https://github.com/2427272221/endoscope-rt-engine"><img src="https://github-readme-stats.vercel.app/api/pin/?username=2427272221&repo=endoscope-rt-engine&theme=tokyonight&hide_border=true" alt="endoscope" /></a>
</div>

| 项目 | 做什么 | 亮点 |
|---|---|---|
| 🧬 [fushiproj](https://github.com/2427272221/fushiproj) · [交互图谱](https://2427272221.github.io/fushiproj/) | 肺腺癌单细胞 + 空间转录组图谱 | 96,699 细胞、7 项稳健变化、三方同向复现、五幕证据叙事 |
| 🔭 [observatory 观星台](https://github.com/2427272221/observatory) · [在线访问](https://2427272221.github.io/observatory/) | 个人星图网站（Astro + Three.js） | 八个微型世界、浑天仪星盘、真实月相与节气环、Markdown 点亮星位 |
| 🎥 [endoscope-rt-engine](https://github.com/2427272221/endoscope-rt-engine) | 内镜视频实时息肉检测与追踪 | C++20 三线程流水线、无锁 SPSC 覆盖环、AVX2 预处理、ByteTrack 追踪、Web 控制台 |

<h2 align="center">🛠️ 我能做什么 · What I Do</h2>

| 🧬 生物医学数据分析 | 📈 通用数据处理 | 💻 软件开发 |
|---|---|---|
| 单细胞 / 空间转录组全流程 | 数据清洗与质量检查 | Python 自动化与脚本工具 |
| 细胞注释、组成与亚群分析 | CSV / Excel / 表格分析 | C++ 程序设计 |
| 通讯推断与空间定位 | 统计检验与效应量报告 | 可复现流水线与版本管理 |
| 学术图表与分析报告 | 可视化与数据报告 | 交互式数据探索工具（规划中） |

<h2 align="center">🧰 技术栈 · Tech Stack</h2>

<div align="center">

<img src="https://skillicons.dev/icons?i=py,cpp,ts,astro,threejs,git,github,linux,vscode&perline=9" alt="core stack" />

<br/><br/>

**数据与生信**

![Scanpy](https://img.shields.io/badge/Scanpy-FF7F0E?style=flat-square)
![AnnData](https://img.shields.io/badge/AnnData-2C9CBF?style=flat-square)
![Squidpy](https://img.shields.io/badge/Squidpy-6A5ACD?style=flat-square)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

**语言与环境**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![WSL2](https://img.shields.io/badge/WSL2-0078D4?style=flat-square&logo=windows&logoColor=white)
![Micromamba](https://img.shields.io/badge/Micromamba-8A2BE2?style=flat-square)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Astro](https://img.shields.io/badge/Astro-FF5D01?style=flat-square&logo=astro&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)
![ONNX Runtime](https://img.shields.io/badge/ONNX%20Runtime-005CED?style=flat-square)

</div>

| 层 | 工具 | 用在什么地方 |
|---|---|---|
| 分析 | Scanpy / AnnData / Squidpy | 单细胞质控、整合、聚类、空间解卷积 |
| 统计 | pandas / NumPy / scikit-learn | 配对检验、CLR 变换、BH 校正、效应量 |
| 可视化 | Matplotlib / Jupyter | UMAP、组成图、空间权重图、学术图表 |
| 工程 | Git / WSL2 / Micromamba | 分阶段提交、环境隔离、可复现运行 |

<h2 align="center">📌 工作原则 · Principles</h2>

> **结论的强度不超过证据的强度。** 强信号报、弱信号降级、阴性结果如实说；参数选择留痕，统计口径先于结果声明。做项目是为了能被追问，而不是为了看起来完成。

<details>
<summary><b>💬 几个常被问到的问题</b></summary>

<br/>

**为什么统计以患者为单位，而不是细胞？**
96,699 个细胞来自 16 位患者，细胞之间不独立。拿细胞数当样本量会把 p 值刷到虚假显著——这是单细胞组成分析最常见的伪重复陷阱。

**为什么阴性结果也写进报告？**
拟时序不支持教科书轨迹、Treg 空间邻近不成立，这些同样是信息。只报阳性结果的项目，经不起追问。

**空间部分为什么标注探索性？**
Visium 切片是肺鳞癌，单细胞参考是肺腺癌。跨组织学类型的解卷积结论强度必须降级，B 谱系聚集区是其中证据最扎实的一项。

**代码和数据能复现吗？**
环境版本锁定、参数决策留痕、关键结论有独立复算脚本；原始数据为公开数据集，可从 GEO 与 10x 重新获取。

</details>

<h2 align="center">🤝 合作与交流 · Collaboration</h2>

- **数据分析合作**：单细胞 / 空间转录组分析、通用数据清洗与统计报告，交付带决策记录与可复现代码
- **学术交流**：肿瘤免疫微环境、空间组学方法、生物医学机器学习，欢迎邮件讨论
- **反馈**：项目方法或结论有疑问，欢迎在 [fushiproj Issues](https://github.com/2427272221/fushiproj/issues) 提问，我会按证据强度回复

<h2 align="center">🕰️ 近期动态 · Timeline</h2>

| 时间 | 事件 |
|---|---|
| 2026-12-27 | 🔭 《观星台》个人星图上线 GitHub Pages；图谱五幕证据叙事上线 |
| 2026-12-26 | 🧬 跨队列复现 + TCGA 互证三方同向；Geneformer 嵌入基准；交互图谱发布 |
| 2026-12-25 | 🎥 内镜引擎 C++20 原生流水线接入 Web 控制台；GitHub 主页重构 |
| 2026-12-22 | 🌱 fushiproj 立项：单细胞 + 空间转录组肿瘤微环境图谱 |

<h2 align="center">🚀 路线图 · Roadmap</h2>

- [x] 单细胞图谱：质控 → 注释 → 组成 → 亚群 → 通讯
- [x] 空间转录组：解卷积与 TLS 候选区域定位
- [x] 整合报告与答辩摘要定版
- [x] 跨队列复现三条核心结论（GSE154826 + TCGA 三方同向）
- [x] TCGA bulk 数据互证：签名丰度、生存与突变负荷关联
- [ ] TLS 成熟度分级与巨噬亚群功能状态拆分
- [x] 交互式单细胞图谱浏览器（五幕叙事 + 四视图，已上线）
- [x] 个人星图网站《观星台》上线
- [x] 内镜实时推理引擎 C++20 原生流水线
- [ ] 蛋白质语言模型变异效应评估小模块

---

<div align="center">

对单细胞、空间组学或数据分析合作感兴趣，欢迎邮件联系。

**Every minute counts.**

<sub>[⬆ 回到顶部](#-关于我--about-me)</sub>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=2,3,5,7&height=110&section=footer" width="100%" alt="footer" />

</div>

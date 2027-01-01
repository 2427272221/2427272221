<!-- pub.kk · 公开场合只用此名 -->

<div align="center">

<img src="assets/hero-rotating.svg" width="100%" alt="pub.kk — Software Engineering × Bioinformatics" />

<img src="https://readme-typing-svg.demolab.com?font=Playfair+Display&size=17&pause=1100&color=2C9CBF&center=true&vCenter=true&width=760&lines=Single-cell+%26+Spatial+Transcriptomics;Cancer+Genomics+%C2%B7+Tumor+Microenvironment;Patient-level+statistics%2C+not+pseudo-replication;Every+minute+counts." alt="typing" />

单细胞与空间转录组 · 癌症基因组学 · 实时推理系统 · 创意前端

<sub>卷首螺旋 · 卷中星图 · 卷尾钤印</sub>

[![GitHub Issues](https://img.shields.io/badge/GitHub-Issues-24292f?style=flat-square&logo=github&logoColor=white)](https://github.com/2427272221/lung-immune-atlas/issues)
[![Atlas](https://img.shields.io/badge/交互图谱-Live-2C9CBF?style=flat-square)](https://2427272221.github.io/lung-immune-atlas/)
[![Observatory](https://img.shields.io/badge/观星台-Live-6A5ACD?style=flat-square)](https://2427272221.github.io/observatory/)

*道阻且长，行则将至。*

![lung-immune-atlas last commit](https://img.shields.io/github/last-commit/2427272221/lung-immune-atlas?style=flat-square&color=2C9CBF&label=lung-immune-atlas) ![observatory last commit](https://img.shields.io/github/last-commit/2427272221/observatory?style=flat-square&color=6A5ACD&label=observatory) ![endoscope last commit](https://img.shields.io/github/last-commit/2427272221/endoscope-rt-engine?style=flat-square&color=9ece6a&label=endoscope)

</div>

---

我是 **pub.kk**，中北大学软件工程本科在读（2022–2026），把软件工程的工程化思维带进生物信息学与生物医学工程。

做分析的习惯：先把数据处理成可复现流水线，再用**患者层面**统计下结论——96,699 个细胞不等于 96,699 个样本。强信号报、弱信号降级、阴性结果如实说；参数选择留决策记录，统计口径先于结果声明。

> **结论的强度，不超过证据的强度。**

| 96,699 | 16 位患者 | 26 → 16 | 3,858 | 7 项 |
|:---:|:---:|:---:|:---:|:---:|
| 质控后细胞 | 10 对肿瘤–正常配对 | 簇 → 大类注释 | Visium spot | 稳健组成变化 |

<div align="center"><img src="assets/divider-anim.svg" width="100%" alt="" /></div>

<div align="center"><img src="assets/beasts-loop.svg" width="100%" alt="浑天仪 · 四神兽星图" /></div>

<div align="center"><sub>万兽朝宗，星图自转</sub></div>

<div align="center"><sub>东方青龙 · 北方玄武 · 西方白虎 · 南方朱雀</sub></div>

<div align="center"><sub>二十八宿环列 · 二十四节气流转</sub></div>

> 夜观天象，昼读细胞。星图与图谱，原是一回事——
> 都是在噪声里，找不肯熄灭的光。

## ☯ 三条线，一个人

<div align="center"><img src="assets/starmap-impasto.svg" width="92%" alt="constellation" /></div>

**研究**读懂细胞，**工程**让推理实时，**造物**把星图做成网站——三条线共用同一套方法：可复现、留痕、结论不超过证据。

## ☰ 乾 · 项目

### ☰ 🧬 [lung-immune-atlas](https://github.com/2427272221/lung-immune-atlas) · [交互图谱](https://2427272221.github.io/lung-immune-atlas/)

肺腺癌单细胞与空间转录组肿瘤微环境图谱。GSE131907 + 10x Visium，从质控、Harmony 整合、Leiden 聚类注释，到患者配对 CLR 组成统计、T/NK 亚群、拟时序、LIANA 通讯与空间解卷积的完整链路。

- **7 项稳健变化**：肿瘤上皮、B 谱系、Treg 相对占比升高；AT1、NK/细胞毒 T 混合簇、巨噬、炎症单核降低（均为相对构成）
- **三方同向复现**：GSE154826（23 对，22/23 同向）+ TCGA-LUAD（509 例）支持 Treg ↑ / NK·细胞毒 ↓ / B ↑
- **阴性结果保留**：拟时序不支持单一效应→耗竭轨迹；Treg 空间邻近控制深度后相关 −0.005，不成立
- 基础模型基准（Geneformer 嵌入）、五幕证据叙事交互图谱已上线；[证据页](https://2427272221.github.io/lung-immune-atlas/?view=evidence)收录 **55 条分级结论与 26 条阴性结果及限制**

```mermaid
%%{init: {'theme':'dark','themeVariables':{'primaryColor':'#161a2e','primaryTextColor':'#c0caf5','primaryBorderColor':'#2C9CBF','lineColor':'#7aa2f7'}}}%%
flowchart LR
    A["GSE131907<br/>100,217 cells"] --> B["QC · Harmony · Leiden<br/>96,699 · 26 clusters"]
    B --> C["16 types<br/>patient-level CLR"]
    C --> D["7 robust changes"]
    C --> E["T/NK · LIANA · Visium"]
    D --> F["Replication<br/>GSE154826 + TCGA"]
    E --> F
    F --> G["Interactive Atlas"]
```

<div align="center">
<img src="https://raw.githubusercontent.com/2427272221/lung-immune-atlas/main/results/figures/06_annotation_umap.png" width="72%" alt="16 major cell types UMAP" />
<br/><sub>16 大类注释 UMAP · 96,699 个细胞的真实图谱</sub>
</div>

#### 关键数字

| 指标 | 结果 | 说明 |
|---|---|---|
| 样本 | 26 个样本 · 16 位患者 | 10 对肿瘤–正常配对，统计以患者为单位 |
| 细胞 | 96,699 / 100,217 | 质控后保留，3,000 高变基因，30 PC + Harmony |
| 注释 | 26 簇 → 16 大类 | 与作者标签一致率 94.49% / 96.22%（清晰谱系） |
| 组成 | **7 项稳健变化** | 预声明标准：q < 0.05 且三套敏感性分析同向 |
| 空间 | 3,858 spot · 142-spot 聚集区 | B 谱系最大聚集区，100 spot 检出 CD79A，TLS 候选 |

#### 核心发现

- **组成偏移**：肿瘤上皮、B 谱系、Treg 相对占比升高；AT1、NK/细胞毒 T 混合簇、巨噬、炎症单核降低（相对构成，不宣称绝对减少；炎症单核与预设相反，如实披露）
- **T/NK 亚群**：混合簇干净拆分——76.10% 两个 NK 簇、11.15% 细胞毒 T（含 γδ）；NK 与细胞毒 T 下降、Treg 上升，**10/10 位患者同向**；Trm 样 CD8 耗竭倾向升高，ILC 样稀有群候选
- **细胞通讯**：LIANA 检出巨噬→Treg IL10、巨噬→CD8 CXCL9/10–CXCR3 与 CD274–PDCD1、巨噬→内皮 VEGF；TGFB、CCL5–CCR5 未过门槛，同样报告
- **基础模型**：Geneformer 嵌入基准，词表覆盖 58.76% 基因 / 90.45% UMI，与传统 PCA+Harmony 对照评估

<details>
<summary><b>🧪 方法严谨性（点开看我怎么防自己骗自己）</b></summary>

- **患者是样本量**：组成统计在患者层面配对检验，不拿细胞数刷显著性
- **组成数据用 CLR**：占比此消彼长，直接比比例会把「被稀释」误读为「真减少」
- **多重检验校正**：16 大类同时检验，报 BH 校正 q 值而非裸 p 值
- **标准预先声明**：稳健性门槛看结果之前定好，三套敏感性分析同向才进结论
- **参数留决策记录**：PC 数、分辨率按粒度与稳定性论证，不按「哪个 q 最好看」选
- **阴性结果进报告**：拟时序、TGFB 通讯、Treg 空间邻近三处阴性完整保留

</details>

<table>
<tr>
<td align="center" width="50%"><img src="https://raw.githubusercontent.com/2427272221/lung-immune-atlas/main/results/figures/06_marker_dotplot.png" width="100%" alt="Marker dotplot"/><br/><sub>标记基因点图</sub></td>
<td align="center" width="50%"><img src="https://raw.githubusercontent.com/2427272221/lung-immune-atlas/main/results/figures/08_tnk_umap_uncorrected_r0p8.png" width="100%" alt="T/NK UMAP"/><br/><sub>T/NK 亚聚类</sub></td>
</tr>
<tr>
<td align="center"><img src="https://raw.githubusercontent.com/2427272221/lung-immune-atlas/main/results/figures/10_sender_receiver.png" width="100%" alt="Communication"/><br/><sub>细胞通讯概览</sub></td>
<td align="center"><img src="https://raw.githubusercontent.com/2427272221/lung-immune-atlas/main/results/figures/11_focus_regions.png" width="100%" alt="Spatial regions"/><br/><sub>空间重点区域</sub></td>
</tr>
</table>

#### 项目阶段

| 阶段 | 内容 | 状态 |
|---|---|---|
| 数据与质控 | GSE131907 获取、验证、QC | ✅ |
| 整合与聚类 | HVG、PCA、Harmony、Leiden 26 簇 | ✅ |
| 细胞注释 | 16 大类映射、双分母一致率 | ✅ |
| 组成统计 | 患者配对 CLR、7 项稳健变化 | ✅ |
| 亚群与状态 | T/NK 亚聚类、CD8 拟时序 | ✅ |
| 细胞通讯 | LIANA 潜在互作筛选 | ✅ |
| 空间分析 | Visium 解卷积、TLS 候选区 | ✅ |
| 跨队列复现 | GSE154826 + TCGA-LUAD 三方同向 | ✅ |
| 交互图谱 | 五幕证据叙事 + 四视图探索器 | ✅ |
| 基础模型 | Geneformer 嵌入基准 | ✅ |

### ☯ 🔭 [observatory 观星台](https://github.com/2427272221/observatory) · [在线访问](https://2427272221.github.io/observatory/)

个人星图网站（Astro + Three.js）：浑天仪入口、真实星空与二十八宿、生成式声景；八个微型世界——造物、研究、视觉、影像、声音、文字、生活、远方，各有专属转场；点灯写句升星、四象图鉴墙、集星册盖印、分享卡、穿云下沉小镇。守夜人陪伴小镇昼夜——屋檐猫、流萤、时间胶囊、年轮星环与回访记忆；四时天光与四季山水随真实时钟流转。节气题诗与三首原创曲、节日灯会、望远镜二十八宿打卡、本机星语墙相继点亮；连星、电台报幕、星门、离线星图、双语题诗与全文检索让星图可读、可搜、可离线漫游。内容逐个点亮，未亮处留白。

### ☲ 🎥 [endoscope-rt-engine](https://github.com/2427272221/endoscope-rt-engine)

内镜视频实时息肉检测与追踪：C++20 三线程流水线、无锁 SPSC 覆盖环、AVX2 预处理与伪影检测、ONNX Runtime CPU 推理、ByteTrack 风格追踪、FastAPI/WebSocket 控制台；磨砂隐私遮罩保护画面外区域，医疗 HUD 准星与象限雷达辅助定位，多片段验证防单例过拟合；息肉幽灵记忆重识别、肠道清洁度代理评分与事件级指标，DICOM / HL7 FHIR 结构化导出与 SHA-256 审计链留痕。工程实践项目，非医疗器械。

<div align="center"><img src="assets/divider-anim.svg" width="100%" alt="" /></div>

![scRNA-seq](https://img.shields.io/badge/scRNA--seq-2C9CBF?style=for-the-badge) ![Spatial](https://img.shields.io/badge/Spatial_Transcriptomics-6A5ACD?style=for-the-badge) ![TME](https://img.shields.io/badge/Tumor_Microenvironment-f7768e?style=for-the-badge) ![Harmony](https://img.shields.io/badge/Harmony-9ece6a?style=for-the-badge) ![LIANA](https://img.shields.io/badge/LIANA-e0af68?style=for-the-badge) ![Geneformer](https://img.shields.io/badge/Geneformer-bb9af7?style=for-the-badge)

## ☲ 离 · 研究兴趣

| 方向 | 关心的问题 |
|---|---|
| 单细胞转录组 | 肿瘤微环境中哪些细胞状态真正偏移？混合簇与稀有群如何识别验证？ |
| 空间转录组 | 邻域关系是否支持通讯推断？TLS 等结构如何定位分级？ |
| 癌症基因组学 | 突变谱与免疫构成有何关联？变异功能如何计算评估？ |
| 生物医学 ML | 蛋白质语言模型与图谱交互工具如何服务生物学问题？ |

<div align="center"><img src="assets/divider-anim.svg" width="100%" alt="" /></div>

## ☱ 兑 · 技术栈

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B20-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Scanpy](https://img.shields.io/badge/Scanpy-2C9CBF?style=flat-square) ![Astro](https://img.shields.io/badge/Astro-FF5D01?style=flat-square&logo=astro&logoColor=white) ![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white) ![ONNX](https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat-square)

**分析** Scanpy / AnnData / Squidpy · pandas / NumPy / scikit-learn · Matplotlib
<div align="center"><img src="https://skillicons.dev/icons?i=py,cpp,ts,astro,threejs,git,github,linux,vscode&theme=dark" alt="tech stack" /></div>

**工程** Python · C++20 · TypeScript / Astro / Three.js · ONNX Runtime · Git / WSL2 / Micromamba

<div align="center"><img src="assets/divider-anim.svg" width="100%" alt="" /></div>

## 原则与问答

> **结论的强度，不超过证据的强度。** 强信号报、弱信号降级、阴性结果如实说；参数选择留痕，统计口径先于结果声明。做项目是为了能被追问，而不是为了看起来完成。

<details>
<summary><b>💬 几个常被问到的问题（点开）</b></summary>

**为什么统计以患者为单位？** 96,699 个细胞来自 16 位患者，细胞不独立。拿细胞数当样本量会刷出虚假显著——伪重复是单细胞组成分析最常见的坑。

**为什么阴性结果也写？** 拟时序不支持教科书轨迹、Treg 空间邻近不成立，同样是信息。只报阳性的项目经不起追问。

**空间部分为什么标探索性？** 切片是肺鳞癌、参考是肺腺癌，跨组织学类型结论必须降级；B 谱系聚集区是其中最扎实的一项。

**能复现吗？** 环境版本锁定、参数决策留痕、关键结论有独立复算脚本；原始数据公开，可从 GEO 与 10x 重新获取。

</details>

## 我能做什么

| 🧬 生物医学数据分析 | 📈 通用数据处理 | 💻 软件开发 |
|---|---|---|
| 单细胞 / 空间转录组全流程 | 数据清洗与质量检查 | Python 自动化与脚本工具 |
| 细胞注释、组成与亚群分析 | CSV / Excel / 表格分析 | C++ 程序设计 |
| 通讯推断与空间定位 | 统计检验与效应量报告 | 可复现流水线与版本管理 |
| 学术图表与分析报告 | 可视化与数据报告 | 交互式数据探索工具 |

## 合作与交流

- **数据分析合作**：单细胞 / 空间转录组分析、通用数据清洗与统计报告，交付带决策记录与可复现代码
- **学术交流**：肿瘤免疫微环境、空间组学方法、生物医学机器学习，欢迎通过 [Issues](https://github.com/2427272221/lung-immune-atlas/issues) 讨论
- **反馈**：方法或结论有疑问，欢迎在 [lung-immune-atlas Issues](https://github.com/2427272221/lung-immune-atlas/issues) 提问，我会按证据强度回复

## 路线图

- [x] 单细胞图谱：质控 → 注释 → 组成 → 亚群 → 通讯 → 空间
- [x] 跨队列复现三条核心结论（GSE154826 + TCGA 三方同向）
- [x] 交互式图谱浏览器（五幕叙事 + 四视图，已上线）
- [x] 个人星图网站《观星台》上线（图鉴墙 · 集星册 · 分享卡 · 守夜人陪伴层 · 四时天光 · 节气题诗与三曲 · 星语墙 · 全文检索）
- [x] 内镜实时推理引擎 C++20 原生流水线
- [ ] TLS 成熟度分级与巨噬亚群功能状态拆分
- [ ] 蛋白质语言模型变异效应评估小模块
- [ ] 观星台内容点亮：八个世界逐个填入真实作品

## ☵ 坎 · 近期动态

- **2027-01-01** [肺腺癌免疫图谱](https://2427272221.github.io/lung-immune-atlas/)迁至 lung-immune-atlas，[证据页](https://2427272221.github.io/lung-immune-atlas/?view=evidence)更新至 38C；观星台节气题诗、三曲、灯会、星语墙与全文检索上线；内镜引擎息肉重识别与结构化导出
- **2026-12-31** 观星台四时天光、四季山水与守夜人陪伴层上线；内镜引擎隐私遮罩与医疗 HUD
- **2026-12-30** 观星台图鉴墙、集星册、分享卡上线
- **2026-12-29** 图谱叙事与证据链深化
- **2026-12-27** 交互图谱五幕叙事上线；观星台与内镜引擎公开
- **2026-12-26** Geneformer 嵌入基准完成；跨队列复现定版
- **下一步** TLS 成熟度分级 · 巨噬亚状态拆分 · 蛋白质语言模型变异模块

---

<div align="center">

对单细胞、空间组学或数据分析合作感兴趣，欢迎通过 [GitHub Issues](https://github.com/2427272221/lung-immune-atlas/issues) 联系我。请勿在公开讨论中提交个人信息或原始样本数据。

*Every minute counts.*

<img src="assets/wuxing.svg" width="420" alt="五行" />

<sub>五行流转，生生不息</sub>

<img src="assets/seal.svg" width="72" alt="观星台印" />

<sub>天行有常 · 星图自转 · 螺旋长明</sub>

</div>

<div align="center"><img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:2C9CBF,100:bb9af7&height=110&section=footer" width="100%" alt="" /></div>

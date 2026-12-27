<!-- pub.kk · 公开场合只用此名 -->

<div align="center">

<img src="assets/hero-rotating.svg" width="100%" alt="pub.kk — Software Engineering × Bioinformatics" />

<img src="https://readme-typing-svg.demolab.com?font=Playfair+Display&size=17&pause=1100&color=2C9CBF&center=true&vCenter=true&width=760&lines=Single-cell+%26+Spatial+Transcriptomics;Cancer+Genomics+%C2%B7+Tumor+Microenvironment;Patient-level+statistics%2C+not+pseudo-replication;Every+minute+counts." alt="typing" />

单细胞与空间转录组 · 癌症基因组学 · 实时推理系统 · 创意前端

[![Email](https://img.shields.io/badge/Email-fangkangkang680%40gmail.com-24292f?style=flat-square&logo=gmail&logoColor=white)](mailto:fangkangkang680@gmail.com)
[![Atlas](https://img.shields.io/badge/交互图谱-Live-2C9CBF?style=flat-square)](https://2427272221.github.io/fushiproj/)
[![Observatory](https://img.shields.io/badge/观星台-Live-6A5ACD?style=flat-square)](https://2427272221.github.io/observatory/)

<img src="assets/title-motto.svg" height="46" alt="道阻且长，行则将至" />

![fushiproj last commit](https://img.shields.io/github/last-commit/2427272221/fushiproj?style=flat-square&color=2C9CBF&label=fushiproj) ![observatory last commit](https://img.shields.io/github/last-commit/2427272221/observatory?style=flat-square&color=6A5ACD&label=observatory) ![endoscope last commit](https://img.shields.io/github/last-commit/2427272221/endoscope-rt-engine?style=flat-square&color=9ece6a&label=endoscope)

</div>

---

<div align="center"><img src="assets/calli-intro.svg" width="78%" alt="我是 pub.kk，中北大学软件工程本科在读，把软件工程的工程化思维带进生物信息学与生物医学工程" /></div>

做分析的习惯：先把数据处理成可复现流水线，再用**患者层面**统计下结论——96,699 个细胞不等于 96,699 个样本。强信号报、弱信号降级、阴性结果如实说；参数选择留决策记录，统计口径先于结果声明。

<div align="center"><img src="assets/calli-principle.svg" width="82%" alt="结论的强度，不超过证据的强度" /></div>

| 96,699 | 16 位患者 | 26 → 16 | 3,858 | 7 项 |
|:---:|:---:|:---:|:---:|:---:|
| 质控后细胞 | 10 对肿瘤–正常配对 | 簇 → 大类注释 | Visium spot | 稳健组成变化 |

<div align="center"><img src="assets/divider-anim.svg" width="100%" alt="" /></div>

<div align="center"><img src="assets/title-lines.svg" height="52" alt="三条线，一个人" /></div>

<div align="center"><img src="assets/constellation2.svg" width="92%" alt="constellation" /></div>

<div align="center"><img src="assets/calli-lines.svg" width="72%" alt="研究读懂细胞，工程让推理实时，造物把星图做成网站" /></div>

三条线共用同一套方法：可复现、留痕、结论不超过证据。

<div align="center"><img src="assets/title-projects.svg" height="52" alt="项目" /></div>

### 🧬 [fushiproj](https://github.com/2427272221/fushiproj) · [交互图谱](https://2427272221.github.io/fushiproj/)

肺腺癌单细胞与空间转录组肿瘤微环境图谱。GSE131907 + 10x Visium，从质控、Harmony 整合、Leiden 聚类注释，到患者配对 CLR 组成统计、T/NK 亚群、拟时序、LIANA 通讯与空间解卷积的完整链路。

- **7 项稳健变化**：肿瘤上皮、B 谱系、Treg 相对占比升高；AT1、NK/细胞毒 T 混合簇、巨噬、炎症单核降低（均为相对构成）
- **三方同向复现**：GSE154826（23 对，22/23 同向）+ TCGA-LUAD（509 例）支持 Treg ↑ / NK·细胞毒 ↓ / B ↑
- **阴性结果保留**：拟时序不支持单一效应→耗竭轨迹；Treg 空间邻近控制深度后相关 −0.005，不成立
- 基础模型基准（Geneformer 嵌入）、五幕证据叙事交互图谱已上线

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
<img src="https://raw.githubusercontent.com/2427272221/fushiproj/main/results/figures/06_annotation_umap.png" width="72%" alt="16 major cell types UMAP" />
<br/><sub>16 大类注释 UMAP · 96,699 个细胞的真实图谱</sub>
</div>

<table>
<tr>
<td align="center" width="50%"><img src="https://raw.githubusercontent.com/2427272221/fushiproj/main/results/figures/06_marker_dotplot.png" width="100%" alt="Marker dotplot"/><br/><sub>标记基因点图</sub></td>
<td align="center" width="50%"><img src="https://raw.githubusercontent.com/2427272221/fushiproj/main/results/figures/08_tnk_umap_uncorrected_r0p8.png" width="100%" alt="T/NK UMAP"/><br/><sub>T/NK 亚聚类</sub></td>
</tr>
<tr>
<td align="center"><img src="https://raw.githubusercontent.com/2427272221/fushiproj/main/results/figures/10_sender_receiver.png" width="100%" alt="Communication"/><br/><sub>细胞通讯概览</sub></td>
<td align="center"><img src="https://raw.githubusercontent.com/2427272221/fushiproj/main/results/figures/11_focus_regions.png" width="100%" alt="Spatial regions"/><br/><sub>空间重点区域</sub></td>
</tr>
</table>

### 🔭 [observatory 观星台](https://github.com/2427272221/observatory) · [在线访问](https://2427272221.github.io/observatory/)

个人星图网站（Astro + Three.js）：八个微型世界——造物、研究、视觉、影像、声音、文字、生活、远方；浑天仪星盘、真实月相与节气环，Markdown 内容点亮星位。

### 🎥 [endoscope-rt-engine](https://github.com/2427272221/endoscope-rt-engine)

内镜视频实时息肉检测与追踪：C++20 三线程流水线、无锁 SPSC 覆盖环、AVX2 预处理、ONNX Runtime CPU 推理、ByteTrack 风格追踪、FastAPI/WebSocket 控制台。工程实践项目，非医疗器械。

<div align="center"><img src="assets/divider-anim.svg" width="100%" alt="" /></div>

![scRNA-seq](https://img.shields.io/badge/scRNA--seq-2C9CBF?style=for-the-badge) ![Spatial](https://img.shields.io/badge/Spatial_Transcriptomics-6A5ACD?style=for-the-badge) ![TME](https://img.shields.io/badge/Tumor_Microenvironment-f7768e?style=for-the-badge) ![Harmony](https://img.shields.io/badge/Harmony-9ece6a?style=for-the-badge) ![LIANA](https://img.shields.io/badge/LIANA-e0af68?style=for-the-badge) ![Geneformer](https://img.shields.io/badge/Geneformer-bb9af7?style=for-the-badge)

<div align="center"><img src="assets/title-research.svg" height="52" alt="研究兴趣" /></div>

| 方向 | 关心的问题 |
|---|---|
| 单细胞转录组 | 肿瘤微环境中哪些细胞状态真正偏移？混合簇与稀有群如何识别验证？ |
| 空间转录组 | 邻域关系是否支持通讯推断？TLS 等结构如何定位分级？ |
| 癌症基因组学 | 突变谱与免疫构成有何关联？变异功能如何计算评估？ |
| 生物医学 ML | 蛋白质语言模型与图谱交互工具如何服务生物学问题？ |

<div align="center"><img src="assets/divider-anim.svg" width="100%" alt="" /></div>

<div align="center"><img src="assets/title-stack.svg" height="52" alt="技术栈" /></div>

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B20-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Scanpy](https://img.shields.io/badge/Scanpy-2C9CBF?style=flat-square) ![Astro](https://img.shields.io/badge/Astro-FF5D01?style=flat-square&logo=astro&logoColor=white) ![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white) ![ONNX](https://img.shields.io/badge/ONNX_Runtime-005CED?style=flat-square)

**分析** Scanpy / AnnData / Squidpy · pandas / NumPy / scikit-learn · Matplotlib
<div align="center"><img src="https://skillicons.dev/icons?i=py,cpp,ts,astro,threejs,git,github,linux,vscode&theme=dark" alt="tech stack" /></div>

**工程** Python · C++20 · TypeScript / Astro / Three.js · ONNX Runtime · Git / WSL2 / Micromamba

<div align="center"><img src="assets/divider-anim.svg" width="100%" alt="" /></div>

<div align="center"><img src="assets/title-faq.svg" height="52" alt="原则与问答" /></div>

<div align="center"><img src="assets/calli-principle.svg" width="82%" alt="结论的强度，不超过证据的强度" /></div> 强信号报、弱信号降级、阴性结果如实说；参数选择留痕，统计口径先于结果声明。做项目是为了能被追问，而不是为了看起来完成。

<details>
<summary><b>💬 几个常被问到的问题（点开）</b></summary>

**为什么统计以患者为单位？** 96,699 个细胞来自 16 位患者，细胞不独立。拿细胞数当样本量会刷出虚假显著——伪重复是单细胞组成分析最常见的坑。

**为什么阴性结果也写？** 拟时序不支持教科书轨迹、Treg 空间邻近不成立，同样是信息。只报阳性的项目经不起追问。

**空间部分为什么标探索性？** 切片是肺鳞癌、参考是肺腺癌，跨组织学类型结论必须降级；B 谱系聚集区是其中最扎实的一项。

**能复现吗？** 环境版本锁定、参数决策留痕、关键结论有独立复算脚本；原始数据公开，可从 GEO 与 10x 重新获取。

</details>

<div align="center"><img src="assets/title-cando.svg" height="52" alt="我能做什么" /></div>

| 🧬 生物医学数据分析 | 📈 通用数据处理 | 💻 软件开发 |
|---|---|---|
| 单细胞 / 空间转录组全流程 | 数据清洗与质量检查 | Python 自动化与脚本工具 |
| 细胞注释、组成与亚群分析 | CSV / Excel / 表格分析 | C++ 程序设计 |
| 通讯推断与空间定位 | 统计检验与效应量报告 | 可复现流水线与版本管理 |
| 学术图表与分析报告 | 可视化与数据报告 | 交互式数据探索工具 |

<div align="center"><img src="assets/title-timeline.svg" height="52" alt="近期动态" /></div>

- **2026-12-27** 交互图谱五幕叙事上线；观星台与内镜引擎公开
- **2026-12-26** Geneformer 嵌入基准完成；跨队列复现定版
- **2026-12-25** 项目矩阵与主页重构
- **下一步** TLS 成熟度分级 · 巨噬亚状态拆分 · 蛋白质语言模型变异模块

---

<div align="center">

对单细胞、空间组学或数据分析合作感兴趣，欢迎 [邮件联系](mailto:fangkangkang680@gmail.com)。

*Every minute counts.*

</div>

<div align="center"><img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:2C9CBF,100:bb9af7&height=110&section=footer" width="100%" alt="" /></div>

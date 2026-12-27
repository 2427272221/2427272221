<!-- 维护说明：公开场合只用 pub.kk；统计卡待数据充实后再加；内容随项目进展更新。 -->

<div align="center">

<img src="assets/banner-aurora.svg" width="100%" alt="pub.kk — Software Engineering × Bioinformatics" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=17&pause=1100&color=2C9CBF&center=true&vCenter=true&width=760&lines=Single-cell+%26+Spatial+Transcriptomics;Cancer+Genomics+%C2%B7+Tumor+Microenvironment;Patient-level+statistics%2C+not+pseudo-replication;Every+minute+counts." alt="typing" />

[![Email](https://img.shields.io/badge/Email-fangkangkang680%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:fangkangkang680@gmail.com)
[![Observatory](https://img.shields.io/badge/%E8%A7%82%E6%98%9F%E5%8F%B0-2427272221.github.io%2Fobservatory-6A5ACD?style=for-the-badge)](https://2427272221.github.io/observatory/)
[![Atlas](https://img.shields.io/badge/%E4%BA%A4%E4%BA%92%E5%9B%BE%E8%B0%B1-Live-9ece6a?style=for-the-badge)](https://2427272221.github.io/fushiproj/)

**道阻且长，行则将至。**

[项目](#-项目--projects) · [研究](#-研究--research) · [技术栈](#-技术栈--tech-stack) · [动态](#-近期动态--timeline) · [联系](#-联系--contact)

</div>

<div align="center"><img src="assets/divider.svg" width="100%" alt="divider" /></div>

## 👋 关于我 · About Me

我是 **pub.kk**，中北大学**软件工程**本科在读（2022–2026），把软件工程的工程化思维带进**生物信息学**与**生物医学工程**：癌症基因组学、单细胞与空间转录组、实时推理系统、创意前端。

做分析的习惯：先把数据处理成**可复现流水线**，再用**患者层面**统计下结论——96,699 个细胞不等于 96,699 个样本。弱信号降级、阴性结果如实报告、每个参数留决策记录。

```typescript
const pubkk = {
  focus: ["single-cell", "spatial transcriptomics", "cancer genomics"],
  builds: ["interactive atlas", "observatory star map", "real-time inference engine"],
  principle: "conclusion strength ≤ evidence strength",
};
```

<div align="center">

| 🧫 96,699 | 👥 16 位患者 | 🔬 26 → 16 | 📍 3,858 | ✅ 7 项 |
|:---:|:---:|:---:|:---:|:---:|
| 质控后细胞 | 10 对配对 | 簇 → 大类 | Visium spot | 稳健组成变化 |

</div>

<div align="center"><img src="assets/divider.svg" width="100%" alt="divider" /></div>

## 🗂️ 项目 · Projects

<div align="center"><img src="assets/constellation2.svg" width="100%" alt="Three projects as a constellation" /></div>

> 三条线，一个人：**研究**把证据做扎实，**造物**把想法做成世界，**工程**把系统做到实时。

### 🧬 fushiproj — 肺腺癌单细胞与空间转录组图谱

[![Repo](https://img.shields.io/badge/GitHub-fushiproj-181717?style=flat-square&logo=github)](https://github.com/2427272221/fushiproj) [![Atlas](https://img.shields.io/badge/%E4%BA%A4%E4%BA%92%E5%9B%BE%E8%B0%B1-Live-9ece6a?style=flat-square)](https://2427272221.github.io/fushiproj/) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)


基于 **GSE131907 + 10x Visium**，从质控、整合、注释到组成统计、亚群、拟时序、通讯、空间定位的完整链路。核心问题：**肿瘤相对配对正常，免疫构成发生了什么可信偏移？**

- **7 项稳健变化**：肿瘤上皮、B 谱系、Treg 相对占比升；AT1、NK/细胞毒混合簇、巨噬、炎症单核降（相对构成，非绝对数量）
- **三方同向复现**：GSE154826（23 对）+ TCGA-LUAD（509 例）支持 Treg ↑ / NK·细胞毒 ↓ / B ↑
- **阴性结果保留**：拟时序不支持单一耗竭轨迹；Treg 空间邻近控制深度后不成立
- 🌐 [交互图谱：五幕证据叙事 + 四视图探索器](https://2427272221.github.io/fushiproj/) · [notebooks](https://github.com/2427272221/fushiproj/tree/main/notebooks) · [决策记录](https://github.com/2427272221/fushiproj/tree/main/notes) · [结果](https://github.com/2427272221/fushiproj/tree/main/results)

```mermaid
%%{init: {'theme':'dark','themeVariables':{'primaryColor':'#1a1b27','primaryTextColor':'#c0caf5','primaryBorderColor':'#2C9CBF','lineColor':'#7aa2f7'}}}%%
flowchart LR
    A["GSE131907<br/>100,217 cells"] --> B["QC · Harmony · Leiden<br/>96,699 cells · 26 clusters"]
    B --> C["16 types<br/>CLR paired test"]
    C --> D["7 robust changes"]
    C --> E["T/NK · LIANA · Visium"]
    D --> F["Replication<br/>GSE154826 + TCGA"]
    E --> F
    F --> G["Interactive Atlas<br/>five-act narrative"]
```

<div align="center">
<img src="https://raw.githubusercontent.com/2427272221/fushiproj/main/results/figures/06_annotation_umap.png" width="62%" alt="16 major cell types UMAP" />
<br/><sub>16 大类注释 UMAP · 96,699 个细胞的真实图谱</sub>
</div>

<details>
<summary><b>🧪 方法严谨性与完整阶段</b></summary>

<br/>

- 患者是样本量，拒绝伪重复；组成数据用 CLR；16 大类 BH 校正报 q 值
- 稳健标准预先声明，三套敏感性分析方向一致才进结论
- 参数按粒度与稳定性论证并留决策记录，不按 q 值好看选
- 阶段：质控 ✅ 整合聚类 ✅ 注释 ✅ 组成 ✅ 亚群 ✅ 通讯 ✅ 空间 ✅ 整合报告 ✅ 复现 ✅ 图谱 UI ✅ Geneformer 基准 ✅

</details>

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

### 🔭 observatory — 《观星台》个人星图

[![Repo](https://img.shields.io/badge/GitHub-observatory-181717?style=flat-square&logo=github)](https://github.com/2427272221/observatory) [![Site](https://img.shields.io/badge/%E5%9C%A8%E7%BA%BF%E8%AE%BF%E9%97%AE-Live-6A5ACD?style=flat-square)](https://2427272221.github.io/observatory/) ![Astro](https://img.shields.io/badge/Astro%20%2B%20Three.js-FF5D01?style=flat-square&logo=astro&logoColor=white)


Astro + Three.js 个人网站：浑天仪星盘、八个微型世界（造物/研究/视觉/影像/声音/文字/生活/远方）、真实月相与节气环，Markdown 内容点亮星位。🌐 [在线访问](https://2427272221.github.io/observatory/)

### 🎥 endoscope-rt-engine — 内镜实时推理引擎

[![Repo](https://img.shields.io/badge/GitHub-endoscope--rt--engine-181717?style=flat-square&logo=github)](https://github.com/2427272221/endoscope-rt-engine) ![C++20](https://img.shields.io/badge/C%2B%2B20-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![ONNX](https://img.shields.io/badge/ONNX%20Runtime-005CED?style=flat-square)


内镜视频息肉检测与跨帧追踪：C++20 三线程流水线、无锁 SPSC 覆盖环形缓冲、AVX2 预处理、ONNX Runtime CPU 推理、ByteTrack 追踪、Web 控制台。核心取舍：采集快于推理时，优先画面新鲜度而非无界排队。

<div align="center"><img src="assets/divider.svg" width="100%" alt="divider" /></div>

## 🧬 研究 · Research

| 方向 | 关心的问题 |
|---|---|
| **单细胞转录组** | 哪些细胞状态真正偏移？混合簇、稀有群如何识别与验证？ |
| **空间转录组** | 邻域关系是否支持通讯推断？TLS 等结构如何定位分级？ |
| **癌症基因组学** | 突变谱与免疫构成如何关联？变异功能如何计算评估？ |
| **生物医学 ML** | 基础模型嵌入、图谱工具如何服务生物学问题？ |

<div align="center">

![scRNA-seq](https://img.shields.io/badge/scRNA--seq-2C9CBF?style=flat-square)
![Spatial](https://img.shields.io/badge/Spatial%20Transcriptomics-6A5ACD?style=flat-square)
![TME](https://img.shields.io/badge/Tumor%20Microenvironment-f7768e?style=flat-square)
![Harmony](https://img.shields.io/badge/Harmony-7aa2f7?style=flat-square)
![LIANA](https://img.shields.io/badge/LIANA-9ece6a?style=flat-square)
![CLR](https://img.shields.io/badge/CLR%20%2B%20BH-e0af68?style=flat-square)

</div>

> **结论的强度不超过证据的强度。** 强信号报、弱信号降级、阴性结果如实说；统计口径先于结果声明。做项目是为了能被追问，而不是为了看起来完成。

<details>
<summary><b>💬 常被问到的问题</b></summary>

<br/>

**为什么以患者为单位？** 96,699 个细胞来自 16 位患者，细胞不独立，拿细胞数当样本量是伪重复。

**为什么报阴性结果？** 只报阳性的项目经不起追问，阴性同样是信息。

**空间为什么探索性？** 切片是肺鳞癌、参考是肺腺癌，跨类型解卷积必须降级。

</details>

<div align="center"><img src="assets/divider.svg" width="100%" alt="divider" /></div>

## 🧰 技术栈 · Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=py,cpp,ts,astro,threejs,git,github,linux,vscode&perline=9" alt="stack" />

<br/><br/>

![Scanpy](https://img.shields.io/badge/Scanpy-FF7F0E?style=flat-square)
![AnnData](https://img.shields.io/badge/AnnData-2C9CBF?style=flat-square)
![Squidpy](https://img.shields.io/badge/Squidpy-6A5ACD?style=flat-square)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![ONNX Runtime](https://img.shields.io/badge/ONNX%20Runtime-005CED?style=flat-square)
![Micromamba](https://img.shields.io/badge/Micromamba-8A2BE2?style=flat-square)
![WSL2](https://img.shields.io/badge/WSL2-0078D4?style=flat-square&logo=windows&logoColor=white)

</div>

| 层 | 工具 | 用途 |
|---|---|---|
| 分析 | Scanpy / AnnData / Squidpy | 单细胞与空间全流程 |
| 统计 | pandas / NumPy / scikit-learn | 配对检验、CLR、BH、效应量 |
| 工程 | C++20 / ONNX Runtime / Git | 实时流水线、版本管理 |
| 前端 | Astro / Three.js / TypeScript | 观星台、交互图谱 |

<div align="center"><img src="assets/divider.svg" width="100%" alt="divider" /></div>

## 🕰️ 近期动态 · Timeline

| 时间 | 事件 |
|---|---|
| 2026-12-27 | 🔭 《观星台》上线；图谱五幕证据叙事上线 |
| 2026-12-26 | 🧬 跨队列复现 + TCGA 三方同向；Geneformer 基准；交互图谱发布 |
| 2026-12-25 | 🎥 内镜引擎 C++20 流水线接入 Web 控制台 |
| 2026-12-22 | 🌱 fushiproj 立项 |

**下一步**：TLS 成熟度分级 · 巨噬亚群拆分 · 蛋白质语言模型变异评估 · 观星台内容点亮

<div align="center"><img src="assets/divider.svg" width="100%" alt="divider" /></div>

## 🤝 联系 · Contact

- **数据分析合作**：单细胞/空间分析、数据清洗与统计报告，交付带决策记录与可复现代码
- **学术交流**：肿瘤免疫微环境、空间组学、生物医学 ML，欢迎邮件 [fangkangkang680@gmail.com](mailto:fangkangkang680@gmail.com)
- **反馈**：[fushiproj Issues](https://github.com/2427272221/fushiproj/issues)

<div align="center">

**Every minute counts.**

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=2,3,5,7&height=110&section=footer" width="100%" alt="footer" />

</div>

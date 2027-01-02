<!-- pub.kk · 公开场合只用此名 -->

<div align="center">

<img src="assets/hero-rotating.svg" width="100%" alt="pub.kk — Software Engineering × Bioinformatics" />

<img src="https://readme-typing-svg.demolab.com?font=Playfair+Display&size=17&pause=1100&color=2C9CBF&center=true&vCenter=true&width=760&lines=Single-cell+%26+Spatial+Transcriptomics;Cancer+Genomics+%C2%B7+Tumor+Microenvironment;Patient-level+statistics%2C+not+pseudo-replication;Every+minute+counts." alt="typing" />

**单细胞与空间转录组 · 癌症基因组学 · 实时推理系统 · 创意前端**

[![交互图谱](https://img.shields.io/badge/交互图谱-Live-2C9CBF?style=flat-square)](https://2427272221.github.io/lung-immune-atlas/)
[![观星台](https://img.shields.io/badge/观星台-Live-6A5ACD?style=flat-square)](https://2427272221.github.io/observatory/)
[![Issues](https://img.shields.io/badge/联系-Issues-24292f?style=flat-square&logo=github&logoColor=white)](https://github.com/2427272221/lung-immune-atlas/issues)

*道阻且长，行则将至。*

</div>

我是 **pub.kk**，中北大学软件工程本科在读（2022–2026），把软件工程的工程化思维带进生物信息学与生物医学工程。做分析的习惯：先把数据处理成可复现流水线，再用**患者层面**统计下结论——96,699 个细胞不等于 96,699 个样本。

> **结论的强度，不超过证据的强度。** 强信号报、弱信号降级、阴性结果如实说。

| 96,699 | 16 位患者 | 26 → 16 | 3,858 | 7 项 |
|:---:|:---:|:---:|:---:|:---:|
| 质控后细胞 | 10 对肿瘤–正常配对 | 簇 → 大类注释 | Visium spot | 稳健组成变化 |

<div align="center"><img src="assets/beasts-loop.svg" width="100%" alt="浑天仪 · 万兽朝宗" /></div>

<div align="center"><sub>万兽朝宗，星图自转 · 东方青龙 · 北方玄武 · 西方白虎 · 南方朱雀</sub></div>

> 夜观天象，昼读细胞。星图与图谱，原是一回事——都是在噪声里，找不肯熄灭的光。

## 卷一 · 三条线，一个人

<div align="center"><img src="assets/starmap-impasto.svg" width="88%" alt="三条线星图" /></div>

**研究**读懂细胞，**工程**让推理实时，**造物**把星图做成网站——三条线共用同一套方法：可复现、留痕、结论不超过证据。

## 卷二 · 研究：肺腺癌免疫图谱

### [lung-immune-atlas](https://github.com/2427272221/lung-immune-atlas) · [交互图谱](https://2427272221.github.io/lung-immune-atlas/) · [证据页](https://2427272221.github.io/lung-immune-atlas/?view=evidence)

GSE131907 单细胞 + 10x Visium 空间转录组，完整链路：质控 → Harmony 整合 → Leiden 聚类注释 → 患者配对 CLR 组成统计 → T/NK 亚群 → LIANA 通讯 → 空间解卷积 → 跨队列复现。证据页收录 **59 条分级结论与 31 条阴性结果及限制**，每条可追溯到分析批次。

- **7 项稳健变化**（相对构成）：肿瘤上皮、B 谱系、Treg 占比升高；AT1、NK/细胞毒 T 混合簇、巨噬、炎症单核降低——炎症单核与预设相反，如实披露
- **三方同向复现**：GSE154826（23 对）+ TCGA-LUAD（509 例）支持 Treg ↑ / NK·细胞毒 ↓ / B ↑
- **T/NK 亚群**：混合簇拆分出两个 NK 簇与细胞毒 T（含 γδ）；NK 与细胞毒 T 下降、Treg 上升，**10/10 位患者同向**
- **阴性结果保留**：拟时序不支持单一效应→耗竭轨迹；Treg 空间邻近控制深度后相关 −0.005，不成立；蛋白层与克隆层验证因公开数据缺测停在边界，如实标注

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
<img src="https://raw.githubusercontent.com/2427272221/lung-immune-atlas/main/results/figures/06_annotation_umap.png" width="68%" alt="16 大类注释 UMAP" />
<br/><sub>16 大类注释 UMAP · 96,699 个细胞的真实图谱（注释一致率 94.49% / 清晰谱系 96.22%）</sub>
</div>

<details>
<summary><b>关键数字与核心发现（点开）</b></summary>

| 指标 | 结果 | 说明 |
|---|---|---|
| 样本 | 26 个样本 · 16 位患者 | 10 对肿瘤–正常配对，统计以患者为单位 |
| 细胞 | 96,699 / 100,217 | 质控后保留，3,000 高变基因，30 PC + Harmony |
| 组成 | **7 项稳健变化** | 预声明标准：q < 0.05 且多套敏感性分析同向 |
| 空间 | 3,858 spot · 142-spot 聚集区 | B 谱系最大聚集区，TLS 候选（未证成熟） |
| 通讯 | LIANA 潜在互作 | 巨噬→Treg IL10 等为表达证据，非信号证明 |
| 基础模型 | Geneformer 嵌入基准 | 与 PCA+Harmony 对照，不替代经典流水线 |

</details>

<details>
<summary><b>方法严谨性：我怎么防自己骗自己（点开）</b></summary>

- **患者是样本量**：组成统计在患者层面配对检验，不拿细胞数刷显著性（伪重复）
- **组成数据用 CLR**：占比此消彼长，直接比比例会把「被稀释」误读为「真减少」
- **多重检验校正**：报 BH 校正 q 值而非裸 p 值；稳健性门槛在看结果之前声明
- **参数留决策记录**：PC 数、分辨率按粒度与稳定性论证，不按「哪个 q 最好看」选
- **阴性与缺测进报告**：拟时序、空间邻近、蛋白/克隆层缺测，完整保留在证据页

</details>

## 卷三 · 造物：观星台

### [observatory](https://github.com/2427272221/observatory) · [在线访问](https://2427272221.github.io/observatory/)

个人星图网站（Astro + Three.js）：浑天仪入口、真实星空与二十八宿、生成式声景，八个微型世界——造物、研究、视觉、影像、声音、文字、生活、远方。

- **陪伴层**：守夜人随真实时钟扫阶、读书、煮茶、提灯、打盹；屋檐猫、流萤、时间胶囊、年轮星环
- **四时天光**：晨雾、日云、晚霞、星夜随访客当地时间流转，四季山水同步换色
- **可玩可藏**：点灯写句升星、四象图鉴墙、集星册盖印、分享卡、望远镜二十八宿打卡、星语墙、全文检索、离线漫游
- 内容逐个点亮，未亮处留白——示例均标注「示例·待园主替换」

## 卷四 · 工程：内镜实时推理

### [endoscope-rt-engine](https://github.com/2427272221/endoscope-rt-engine)

内镜视频实时息肉检测与追踪（C++20）：三线程流水线、无锁 SPSC 覆盖环、AVX2 预处理、ONNX Runtime CPU 推理、ByteTrack 风格追踪、FastAPI/WebSocket 控制台。

- **临床向细节**：磨砂隐私遮罩、医疗 HUD 准星与象限雷达、息肉幽灵记忆重识别、肠道清洁度代理评分
- **结构化导出**：DICOM / HL7 FHIR 导出与 SHA-256 审计链留痕；多片段验证防单例过拟合
- 工程实践项目，非医疗器械

## 卷五 · 工具箱

**分析** Scanpy / AnnData / Squidpy · pandas / NumPy / scikit-learn · Matplotlib
**工程** Python · C++20 · TypeScript / Astro / Three.js · ONNX Runtime · Git / WSL2 / Micromamba

<div align="center"><img src="https://skillicons.dev/icons?i=py,cpp,ts,astro,threejs,git,github,linux,vscode&theme=dark" alt="tech stack" /></div>

**研究兴趣**：单细胞与空间转录组中的细胞状态偏移 · TLS 等空间结构定位分级 · 突变谱与免疫构成 · 蛋白质语言模型与图谱交互工具

## 卷六 · 近况与下一步

- **2027-01-02** 图谱证据更新至 59 条结论 / 31 条限制，蛋白层与克隆层验证停在数据边界并如实标注
- **2027-01-01** 图谱迁至 lung-immune-atlas；观星台节气题诗、三曲、灯会、星语墙、全文检索上线；内镜引擎息肉重识别与结构化导出
- **2026-12-31** 观星台四时天光与守夜人陪伴层上线；内镜引擎隐私遮罩与医疗 HUD
- **2026-12-27** 交互图谱五幕叙事上线；观星台与内镜引擎公开

**下一步**：TLS 成熟度分级 · 巨噬亚状态拆分 · 蛋白质语言模型变异模块 · 观星台八境内容逐个点亮

---

<div align="center">

单细胞、空间组学或数据分析合作，欢迎通过 [GitHub Issues](https://github.com/2427272221/lung-immune-atlas/issues) 联系。请勿在公开讨论中提交个人信息或原始样本数据。

*Every minute counts.*

<img src="assets/wuxing.svg" width="420" alt="五行流转" />

<sub>五行流转，生生不息</sub>

<img src="assets/seal.svg" width="64" alt="观星台印" />

<sub>天行有常 · 星图自转 · 螺旋长明</sub>

</div>

<div align="center"><img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:2C9CBF,100:bb9af7&height=90&section=footer" width="100%" alt="" /></div>

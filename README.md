<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&color=gradient&customColorList=2,3,5,7,12&height=250&section=header&text=kk&fontSize=84&fontAlignY=42&desc=Software%20Engineering%20%C3%97%20Bioinformatics&descAlignY=64&descSize=21&animation=fadeIn" width="100%" alt="header" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=17&pause=1100&color=2C9CBF&center=true&vCenter=true&width=760&lines=Single-cell+%26+Spatial+Transcriptomics;Cancer+Genomics+%C2%B7+Tumor+Microenvironment;Patient-level+statistics%2C+not+pseudo-replication;Every+minute+counts." alt="typing" />

<br/>

[![Email](https://img.shields.io/badge/Email-fangkangkang680%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:fangkangkang680@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-2427272221-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/2427272221)
![Focus](https://img.shields.io/badge/Focus-Biomedical%20Data%20Science-2C9CBF?style=for-the-badge)

[![Followers](https://img.shields.io/github/followers/2427272221?style=flat-square&logo=github&label=Followers&color=2C9CBF)](https://github.com/2427272221)
![Profile views](https://komarev.com/ghpvc/?username=2427272221&style=flat-square&color=2C9CBF&label=Profile+views)
[![fushiproj last commit](https://img.shields.io/github/last-commit/2427272221/fushiproj?style=flat-square&logo=github&label=fushiproj&color=6A5ACD)](https://github.com/2427272221/fushiproj)

</div>

<div align="center"><img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=2,3,5,7&height=5" width="100%" alt="divider" /></div>

## 👋 关于我 · About Me

中北大学**软件工程**本科在读（2022–2026），正在把软件工程的工程化思维带进**生物信息学**：关注癌症基因组学、单细胞与空间转录组，以及机器学习在生物医学数据中的应用。

我做分析的习惯是：先把数据处理成**可复现的流水线**，再用**患者层面**的统计下结论——96,699 个细胞不等于 96,699 个样本，伪重复是我最警惕的坑。弱信号降级、阴性结果如实报告、每个参数留决策记录，这是我认为一个项目「真做过」的证据。

除了生信，我也承接通用数据工作：数据清洗与质量检查、表格 / CSV / Excel 分析、统计检验、学术可视化与 Python 自动化。

| 🔭 当前专注 | 🌱 正在学习 | 🧭 下一步 | 📫 联系我 |
|:---:|:---:|:---:|:---:|
| 肺腺癌单细胞 + 空间转录组<br/>肿瘤微环境图谱 | 癌症基因组学<br/>空间组学方法 · 生物医学 ML | 跨队列复现 · TCGA 互证<br/>交互式图谱浏览器 | [fangkangkang680@gmail.com](mailto:fangkangkang680@gmail.com) |

<div align="center">

<img src="https://readmefx.potenfyr.in/neofetch?username=2427272221&theme=tokyo-night" alt="Terminal card" />

</div>

```bash
$ whoami
kk — software engineering × bioinformatics

$ cat focus.txt
single-cell RNA-seq · spatial transcriptomics · cancer genomics

$ ./run_pipeline.sh --data GSE131907 --stats patient-level
✓ QC 96,699 cells  ✓ Harmony + Leiden  ✓ CLR paired test  ✓ 7 robust changes

$ echo $MOTTO
Every minute counts.
```

## 🧬 研究兴趣 · Research Interests

| 方向 | 关心的问题 |
|---|---|
| **单细胞转录组** | 肿瘤微环境里哪些细胞状态真正发生了偏移？混合簇、稀有群如何识别与验证？ |
| **空间转录组** | 细胞在组织中的邻域关系是否支持通讯推断？TLS 等结构如何定位与分级？ |
| **癌症基因组学** | 突变谱与免疫构成之间有什么关联？变异功能如何用计算方法评估？ |
| **生物医学机器学习** | 蛋白质语言模型、图谱交互工具等计算方法如何服务于生物学问题？ |

<div align="center"><img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=2,3,5,7&height=5" width="100%" alt="divider" /></div>

## ⭐ 精选项目 · Featured Project

### [fushiproj — 肺腺癌单细胞与空间转录组肿瘤微环境图谱](https://github.com/2427272221/fushiproj)

<div align="center">

[![fushiproj](https://github-readme-stats.vercel.app/api/pin/?username=2427272221&repo=fushiproj&theme=tokyonight&hide_border=true)](https://github.com/2427272221/fushiproj)

</div>

> 基于公开数据 **GSE131907** 与 **10x Visium** 肺癌切片，构建从质控、整合、聚类注释，到组成统计、亚群分析、拟时序、细胞通讯与空间定位的完整分析链路。核心问题：**肿瘤组织相对配对正常组织，免疫构成发生了什么可信的偏移？**

<div align="center">

![Cells](https://img.shields.io/badge/Cells-96%2C699-2C9CBF?style=flat-square)
![Patients](https://img.shields.io/badge/Patients-16%20%C2%B7%2010%20paired-2C9CBF?style=flat-square)
![Clusters](https://img.shields.io/badge/Clusters-26%20%E2%86%92%2016%20types-2C9CBF?style=flat-square)
![Spots](https://img.shields.io/badge/Visium%20Spots-3%2C858-2C9CBF?style=flat-square)
![Stack](https://img.shields.io/badge/Scanpy%20%2B%20Squidpy-Python-3776AB?style=flat-square&logo=python&logoColor=white)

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
| 整合报告 | 全链路结论与边界汇总 | 🔄 |
| 跨队列复现 | 第二队列验证核心结论 | 📋 计划 |
| 交互图谱 UI | UMAP / 组成 / 基因查询 / 空间视图 | 📋 计划 |

<div align="center"><img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=2,3,5,7&height=5" width="100%" alt="divider" /></div>

## 🛠️ 我能做什么 · What I Do

| 🧬 生物医学数据分析 | 📈 通用数据处理 | 💻 软件开发 |
|---|---|---|
| 单细胞 / 空间转录组全流程 | 数据清洗与质量检查 | Python 自动化与脚本工具 |
| 细胞注释、组成与亚群分析 | CSV / Excel / 表格分析 | C++ 程序设计 |
| 通讯推断与空间定位 | 统计检验与效应量报告 | 可复现流水线与版本管理 |
| 学术图表与分析报告 | 可视化与数据报告 | 交互式数据探索工具（规划中） |

## 🧰 技术栈 · Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=py,cpp,git,github,linux,vscode&perline=6" alt="core stack" />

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

</div>

| 层 | 工具 | 用在什么地方 |
|---|---|---|
| 分析 | Scanpy / AnnData / Squidpy | 单细胞质控、整合、聚类、空间解卷积 |
| 统计 | pandas / NumPy / scikit-learn | 配对检验、CLR 变换、BH 校正、效应量 |
| 可视化 | Matplotlib / Jupyter | UMAP、组成图、空间权重图、学术图表 |
| 工程 | Git / WSL2 / Micromamba | 分阶段提交、环境隔离、可复现运行 |

## 📌 工作原则 · Principles

> **结论的强度不超过证据的强度。** 强信号报、弱信号降级、阴性结果如实说；参数选择留痕，统计口径先于结果声明。做项目是为了能被追问，而不是为了看起来完成。

## 🚀 路线图 · Roadmap

- [x] 单细胞图谱：质控 → 注释 → 组成 → 亚群 → 通讯
- [x] 空间转录组：解卷积与 TLS 候选区域定位
- [ ] 整合报告与答辩摘要定版
- [ ] 跨队列复现三条核心结论（Treg ↑ / NK ↓ / B 谱系 ↑）
- [ ] TCGA bulk 数据互证：签名丰度、生存与突变负荷关联
- [ ] TLS 成熟度分级与巨噬亚群功能状态拆分
- [ ] 交互式单细胞图谱浏览器（UMAP / 基因查询 / 空间视图）
- [ ] 蛋白质语言模型变异效应评估小模块

<div align="center"><img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=2,3,5,7&height=5" width="100%" alt="divider" /></div>

## 📊 GitHub 数据 · Stats

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=2427272221&show_icons=true&hide_border=true&theme=tokyonight" alt="GitHub stats" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=2427272221&layout=compact&hide_border=true&theme=tokyonight" alt="Top languages" />

<br/>

<img src="https://streak-stats.demolab.com/?user=2427272221&theme=tokyonight&hide_border=true" alt="GitHub streak" />

<br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=2427272221&theme=tokyo-night&hide_border=true" width="100%" alt="Activity graph" />

<br/>

<img src="https://github-profile-trophy.vercel.app/?username=2427272221&theme=onedark&no-frame=true&no-bg=true&column=7&margin-w=6" alt="Trophies" />

<br/><br/>

### 🐍 贡献蛇 · Contribution Snake

[![Contribution snake](https://gitshine.com/card/2427272221?layout=snake&theme=tokyonight)](https://github.com/2427272221)

<br/>

### 🏙️ 3D 贡献城市 · Contribution City

[![3D contribution city](https://gitshine.com/card/2427272221?layout=city&theme=tokyonight)](https://github.com/2427272221)

<br/>

<br/>

### 🎮 更多动态 · More Live Cards

<img src="https://readmefx.potenfyr.in/achievements?username=2427272221&limit=15&theme=tokyo-night" alt="GitHub achievements" />

<br/><br/>

<table>
<tr>
<td align="center"><img src="https://readmefx.potenfyr.in/pulse?username=2427272221&animate=true&width=420&theme=tokyo-night" alt="Year pulse" /></td>
<td align="center"><img src="https://readmefx.potenfyr.in/hours?username=2427272221&tz=Asia%2FShanghai&theme=tokyo-night" alt="Commit hours" /></td>
</tr>
<tr>
<td align="center"><img src="https://readmefx.potenfyr.in/leetcode?username=pubkk&theme=tokyo-night" alt="LeetCode" /></td>
<td align="center"><img src="https://readmefx.potenfyr.in/yearstrip?username=2427272221&years=3&animate=true&width=420&theme=tokyo-night" alt="Year strip" /></td>
</tr>
</table>

<br/>

<img src="https://readmefx.potenfyr.in/timeline?username=2427272221&limit=4&theme=tokyo-night" alt="Recent activity" />

<br/><br/>

<img src="https://readmefx.potenfyr.in/joke?source=auto&sfw=true&theme=tokyo-night&width=680" alt="Dev joke" />

<br/><br/>

<img src="https://quotes-github-readme.vercel.app/api?type=horizontal&theme=tokyonight" alt="Quote" />

</div>

---

<div align="center">

对单细胞、空间组学或数据分析合作感兴趣，欢迎邮件联系。

**Every minute counts.**

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=2,3,5,7&height=110&section=footer" width="100%" alt="footer" />

</div>

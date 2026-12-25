<div align="center">

# 你好，我是 kk

**软件工程 × 生物信息学 | Software Engineering × Bioinformatics**

用计算方法理解肿瘤微环境 · Turning biomedical data into defensible conclusions

[![Email](https://img.shields.io/badge/Email-fangkangkang680%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:fangkangkang680@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-2427272221-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/2427272221)

*Every minute counts.*

</div>

---

## 关于我 · About

中北大学软件工程本科在读（2022–2026），关注**癌症基因组学、单细胞与空间转录组**，以及机器学习在生物医学数据中的应用。

我的工作方式偏工程化：先把数据处理成可复现的流水线，再用患者层面的统计而不是细胞层面的伪重复下结论；弱信号和阴性结果如实报告，不硬凑故事。

除了生信，我也做通用数据工作：数据清洗、表格 / CSV / Excel 分析、统计检验、可视化与 Python 自动化。

- 🔭 **当前专注**：肺腺癌单细胞 + 空间转录组肿瘤微环境图谱
- 🌱 **正在学习**：癌症基因组学、空间组学方法、生物医学机器学习
- 🧭 **下一步**：跨队列复现、TCGA bulk 数据互证、交互式单细胞图谱浏览器
- 📫 **联系我**：[fangkangkang680@gmail.com](mailto:fangkangkang680@gmail.com)

## 精选项目 · Featured Project

### [fushiproj — 肺腺癌单细胞与空间转录组肿瘤微环境图谱](https://github.com/2427272221/fushiproj)

基于公开数据 GSE131907 与 10x Visium 肺癌切片，构建从质控、整合、聚类注释到组成统计、亚群分析、细胞通讯与空间定位的完整分析链路。

| 指标 | 结果 |
|---|---|
| 样本 | 26 个样本 · 16 位患者 · 10 对肿瘤–正常配对 |
| 细胞 | 质控后保留 96,699 / 100,217 个细胞 |
| 注释 | 26 个聚类 → 16 个大类，与作者标签一致率 94.49%（主口径） |
| 组成分析 | 患者配对 CLR + BH 校正，7 项稳健变化（Treg、B 谱系等相对升高；NK / 细胞毒 T 混合簇等相对降低） |
| 空间分析 | 3,858 个 Visium spot 解卷积，定位 142-spot B 谱系聚集区作为 TLS 候选区域 |

**方法要点**：Harmony 批次整合 · Leiden 聚类 · 组成数据的 CLR 变换 · 预先声明的稳健性标准与敏感性分析 · T/NK 亚聚类 · 拟时序（阴性结果如实报告）· LIANA 细胞通讯 · 空间解卷积与留出基因验证

**技术栈**：Python · Scanpy / AnnData · pandas · NumPy · scikit-learn · Matplotlib · Jupyter · WSL2 / Micromamba

## 我能做什么 · What I Do

| 生物医学数据分析 | 通用数据处理 | 软件开发 |
|---|---|---|
| 单细胞 / 空间转录组分析 | 数据清洗与质量检查 | Python 自动化与脚本工具 |
| 细胞注释、组成与亚群分析 | CSV / Excel / 表格分析 | C++ 程序设计 |
| 统计检验、多重校正与效应量报告 | 统计分析与学术可视化 | Git 版本管理与可复现工作流 |

## 技术栈 · Tech Stack

**核心语言**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)

**数据与生信**

![Scanpy](https://img.shields.io/badge/Scanpy-FF7F0E?style=flat-square)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

**工具与环境**

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![WSL2](https://img.shields.io/badge/WSL2-0078D4?style=flat-square&logo=windows&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white)

## GitHub 数据 · Stats

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=2427272221&show_icons=true&hide_border=true&theme=transparent" alt="GitHub stats" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=2427272221&layout=compact&hide_border=true&theme=transparent" alt="Top languages" />

</div>

---

<div align="center">

对单细胞、空间组学或数据分析合作感兴趣，欢迎邮件联系。

</div>

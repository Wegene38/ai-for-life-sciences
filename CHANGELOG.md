# 更新日志

每日笔记的更新记录见 git 历史和 [daily/README.md](daily/README.md)。这里记录资源库、路线和维护流程的变化。

## 2026-12-29

- 第 8 周资源维护：
  - [03 机器学习与深度学习](resources/03-machine-learning-deep-learning.md)：新增三份本周用到并核实的免费资源——TensorFlow Playground（交互式理解隐藏层/激活/学习率，配合 Day 050）、Goodfellow《Deep Learning》免费电子书（第 7 章正则化，配合 Day 054）、PyTorch 官方 Reproducibility 文档（随机源与确定性设置，配合 Day 055）。
- 链接检查：本周新增链接（playground.tensorflow.org、deeplearningbook.org、pytorch.org/docs）均经核实、指向官方页面、格式正确；03 节深度学习小节原有链接（d2l、udlbook、learnpytorch.io、PyTorch 教程等）本周引用时均可访问。

## 2026-12-22

- 第 7 周资源维护：
  - [03 机器学习与深度学习](resources/03-machine-learning-deep-learning.md)：新增三份本周用到并核实的免费资源——SHAP 官方文档（配合 Day 047 可解释性）、Distill《How to Use t-SNE Effectively》与 Google PAIR《Understanding UMAP》（两份降维可视化的交互式解读，配合 Day 046）；并给 Molnar《Interpretable Machine Learning》补注第 3 版的相关章节。
- 链接检查：本周 03 节新增与引用的外部链接（statlearning.com、christophm.github.io、scikit-learn.org、shap.readthedocs.io、distill.pub、pair-code.github.io）均经网络搜索核实、指向官方页面、格式正确。

## 2026-12-15

- 第 6 周资源维护：
  - [03 机器学习与深度学习](resources/03-machine-learning-deep-learning.md)：新增 scikit-learn 官方《常见陷阱与推荐做法》（Common pitfalls and recommended practices），正好覆盖本周 Day 039–040 的交叉验证、数据泄漏与 Pipeline 主题。
- 链接检查：抽查 03 节引用的 GitHub 仓库（ISLP_labs、leedl-tutorial、pumpkin-book、thorough-pytorch、nanoGPT）均可访问；其中 leedl-tutorial 的 README 位于 `docs/` 子目录，仓库链接本身正常，无需修改。

## 2026-12-08

- 第 5 周资源维护：
  - [02 生命科学与生物信息学](resources/02-life-science-bioinformatics.md)：新增「编程访问（API）」小节，收录 UniProt REST API 查询帮助、RCSB PDB Data API、ChEMBL Data Web Services 三份文档（均已核实），配合 Day 035 的数据获取脚本项目。
- 链接检查：仓库中引用的 96 个 GitHub 仓库全部可以访问，未发现失效链接。

## 2026-12-01

- 第 4 周资源维护：
  - [01 编程与数学基础](resources/01-programming-math.md)：概率、统计与信息论部分补充 Introduction to Probability（Blitzstein & Hwang）免费在线版、3Blue1Brown 概率专题、Statistics Done Wrong、Ioannidis 2005、Visual Information Theory 和 3Blue1Brown 的 Wordle 信息论一课。
  - [03 机器学习与深度学习](resources/03-machine-learning-deep-learning.md)：新增 ISLP Python 实验 Notebook、ESL 免费 PDF 和 MLU-Explain 交互式文章。
- 新建 [frontier/2026-12.md](frontier/2026-12.md) 和 daily/2026-12/ 目录。
- 链接检查：仓库中引用的 94 个 GitHub 仓库（含本次新增的 ISLP_labs）全部可以访问，未发现失效链接。

## 2026-11-24

- 第 3 周资源维护：
  - [01 编程与数学基础](resources/01-programming-math.md)：线性代数部分补充 SVD 与 PCA 在生物数据中的两篇经典应用（Alter et al. 2000；Novembre et al. 2008），微积分与优化部分补充《动手学深度学习》2.5 自动微分。
  - [03 机器学习与深度学习](resources/03-machine-learning-deep-learning.md)：新增 3Blue1Brown 神经网络系列。
- 链接检查：仓库中引用的 91 个 GitHub 仓库全部可以访问，未发现失效链接。

## 2026-11-17

- 第 2 周资源维护：
  - [01 编程与数学基础](resources/01-programming-math.md)：补充 Ten Simple Rules for Reproducible Computational Research、The Turing Way、Ten Simple Rules for Better Figures、Beyond Bar and Line Graphs；PDSH 条目注明 pandas 3 的变化。
  - [02 生命科学与生物信息学](resources/02-life-science-bioinformatics.md)：补充 Biopython 新版教程、NCBI GenBank 示例记录、PDB-101 数据指南、RNA-seq 最佳实践综述（Conesa et al. 2016）和 Bioconductor rnaseqGene 工作流。
  - [05 基因组学](resources/05-genomics.md)：新增 AlphaGenome 2 与 AlphaGenome Atlas。
  - [12 工具与算力](resources/12-tools-compute.md)：新增 gemmi、Biotite、fastp、SeqKit、pysam、PyDESeq2，以及锁文件工具 conda-lock、uv、pip-tools。
- 链接检查：仓库中引用的 80 个 GitHub 仓库全部可以访问，未发现失效链接。

## 2026-11-10

- 第 1 周资源维护：
  - [01 编程与数学基础](resources/01-programming-math.md)：补充 Missing Semester 2026 新版、《Pro Git》中文版、The Linux Command Line，以及两篇 Ten Simple Rules（用好 Git 与 GitHub、生物学家学编程）。
  - [12 工具与算力](resources/12-tools-compute.md)：补充 Bioconda、nbstripout、Jupytext、GitHub CLI、清华 TUNA 镜像，以及 Anaconda `defaults` 频道的条款说明。
  - [13 前沿追踪与社区](resources/13-frontier-community.md)：新增“读论文与学习方法”小节。
  - [06 蛋白质](resources/06-proteins.md)：新增 RFD4-Proteina，以及 AlphaFold DB API 文档和 v6 接口变更提示。
  - [07 小分子与药物发现](resources/07-drug-discovery.md)：新增 CheMeleon。
- AlphaFold DB 已升级到 v6，接口中 `entryId` 改名为 `modelEntityId`、不再提供 PAE 图片；Day 001 与 Day 007 的代码使用的 `pdbUrl` 字段仍然存在。

## 2026-11-05

- 修正 [CLAUDE.md](CLAUDE.md) 第 2 步查找下一课的命令：原来的 `grep '⏳'` 会先匹配到课程表开头说明文字里的 ⏳，现在只匹配表格行。

## 2026-11-04

- 建库：26 周学习路线（[ROADMAP.md](ROADMAP.md)）、182 天逐日课程表（[SYLLABUS.md](SYLLABUS.md)）、14 个分类资源文件（[resources/](resources/README.md)）、实战项目清单（[projects/](projects/README.md)）、前沿速递（[frontier/](frontier/README.md)）。
- 资源核实：所有 GitHub 仓库链接都确认存在；其他链接通过网络搜索交叉核实。
- 发布 [Day 001](daily/2026-11/day001-2026-11-04.md)；开启每日自动更新（北京时间早上），流程见 [CLAUDE.md](CLAUDE.md)，校验脚本见 [scripts/validate.py](scripts/validate.py)。

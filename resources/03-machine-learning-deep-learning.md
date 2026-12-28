# 03 · 机器学习与深度学习

[← 返回资源库](README.md)

## 机器学习

| 资源 | 形式 | 说明 |
|---|---|---|
| ⭐ [An Introduction to Statistical Learning with Python（ISLP）](https://www.statlearning.com/) | 📖📹💻 | 统计学习最佳入门，免费 PDF + Python 实验 |
| 🆕 [ISLP Python 实验 Notebook](https://github.com/intro-stat-learning/ISLP_labs) | 💻 | ISLP 每章配套的 Jupyter Notebook，可在 Colab 中直接打开（先 `pip install ISLP`） |
| 🆕 [The Elements of Statistical Learning（ESL）](https://web.stanford.edu/~hastie/Papers/ESLII.pdf) | 📖 | ISLP 的进阶版，作者提供免费 PDF；第 7 章讲模型评估与选择，7.10.2 节“错误与正确的交叉验证”必读 |
| 🆕 [MLU-Explain](https://mlu-explain.github.io/) | 交互 | Amazon 机器学习大学的交互式图解文章，例如偏差-方差权衡（拖动滑块调节 LOESS 平滑度和 KNN 的 k） |
| ⭐🇨🇳 [李宏毅 机器学习 2021](https://speech.ee.ntu.edu.tw/~hylee/ml/2021-spring.php) | 🎓📹 | 最受欢迎的中文 ML / DL 课程，含作业 |
| 🇨🇳 [李宏毅深度学习教程（“苹果书”，Datawhale）](https://github.com/datawhalechina/leedl-tutorial) | 📖 | 基于李宏毅课程整理的教材，免费 PDF |
| 🇨🇳 [南瓜书（《机器学习》公式推导）](https://github.com/datawhalechina/pumpkin-book) | 📖 | 周志华“西瓜书”的公式详解 |
| [Machine Learning Specialization（吴恩达）](https://www.coursera.org/specializations/machine-learning-introduction) | 🎓📹 | 入门友好；旁听政策以页面为准，B 站有中文字幕搬运 |
| [Google Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course) | 🎓 | 短小精悍，多语言 |
| [Stanford CS229 Machine Learning](https://cs229.stanford.edu/) | 🎓 | 讲义推导扎实 |
| [scikit-learn 用户指南](https://scikit-learn.org/stable/user_guide.html) | 📖 | 算法说明 + 最佳实践 |
| 🆕 [scikit-learn：常见陷阱与推荐做法](https://scikit-learn.org/stable/common_pitfalls.html) | 📖 | 官方指南：数据泄漏、先划分再预处理、特征选择泄漏、用 Pipeline 防泄漏、`random_state` 复现——本周 Day 039–040 最佳实践的权威总结 |
| [Kaggle Learn](https://www.kaggle.com/learn) | 🎓💻 | 免费微课程，浏览器内练习 |
| [Interpretable Machine Learning（Christoph Molnar）](https://christophm.github.io/interpretable-ml-book/) | 📖 | 可解释性方法全面梳理；第 3 版（2025）含 Permutation Feature Importance、Partial Dependence Plot、SHAP 等章节 |
| 🆕 [SHAP 官方文档](https://shap.readthedocs.io/en/latest/) | 📖💻 | 用 Shapley 值解释模型预测：入门教程 + `TreeExplainer` 等用法，可加性与全局/局部解释（配合 Day 047） |
| 🆕 [Distill：How to Use t-SNE Effectively](https://distill.pub/2016/misread-tsne/) | 交互 | 交互式演示 t-SNE 的陷阱：perplexity 的影响、簇大小/簇间距离不可读、噪声会显得像结构（配合 Day 046） |
| 🆕 [Google PAIR：Understanding UMAP](https://pair-code.github.io/understanding-umap/) | 交互 | 交互式理解 UMAP 的 `n_neighbors`/`min_dist`，以及它与 t-SNE 的异同（配合 Day 046） |
| [Ten quick tips for machine learning in computational biology](https://doi.org/10.1186/s13040-017-0155-3) | 📄 | Chicco 2017：生物数据上做 ML 的常见坑 |

## 深度学习

| 资源 | 形式 | 说明 |
|---|---|---|
| ⭐🇨🇳 [《动手学深度学习》（d2l，李沐等）](https://zh.d2l.ai/) | 📖💻📹 | 中文首选，理论 + PyTorch 代码；[B 站课程视频](https://space.bilibili.com/1567748478)；[英文版](https://d2l.ai/) |
| ⭐ [Understanding Deep Learning（Simon Prince）](https://udlbook.github.io/udlbook/) | 📖💻 | 2023 年 MIT Press，免费 PDF + Notebook，图示极清晰 |
| [Deep Learning: Foundations and Concepts（Bishop & Bishop）](https://www.bishopbook.com/) | 📖 | 2024 年新教材，可免费在线阅读 |
| ⭐ [Neural Networks: Zero to Hero（Andrej Karpathy）](https://karpathy.ai/zero-to-hero.html) | 📹💻 | 从 micrograd 写到 GPT，代码驱动 |
| 🆕🇨🇳 [3Blue1Brown：神经网络系列](https://www.3blue1brown.com/topics/neural-networks) | 📹 | 用动画讲神经网络、梯度下降和反向传播（含 Backpropagation calculus 一集）；B 站有官方双语版 |
| [Practical Deep Learning for Coders（fast.ai）](https://course.fast.ai/) | 🎓📹 | 自顶向下，先做出东西再讲原理 |
| [MIT 6.S191 Introduction to Deep Learning](http://introtodeeplearning.com/) | 🎓📹 | 每年更新，有完整录像 |
| [Stanford CS231n](https://cs231n.stanford.edu/) | 🎓 | CNN 与视觉，课程笔记经典 |
| [Stanford CS224n](https://web.stanford.edu/class/cs224n/) | 🎓 | NLP 与 Transformer |
| [PyTorch 官方教程](https://pytorch.org/tutorials/) | 📖💻 | “Learn the Basics”系列 |
| [Learn PyTorch for Deep Learning](https://www.learnpytorch.io/) | 📖💻 | Daniel Bourke 的免费在线书 |
| 🇨🇳 [深入浅出 PyTorch（Datawhale）](https://github.com/datawhalechina/thorough-pytorch) | 📖💻 | 中文 PyTorch 教程 |
| [A Recipe for Training Neural Networks](https://karpathy.github.io/2019/04/25/recipe/) | 博客 | Karpathy 的训练调试经验 |
| [Neuromatch Academy：Deep Learning](https://deeplearning.neuromatch.io/) | 🎓💻 | 带 Colab 的完整课程材料（材料免费，暑期课程本身收费） |
| [A Gentle Introduction to Conformal Prediction](https://arxiv.org/abs/2107.07511) | 📄 | 不确定性量化入门教程 |
| 🆕 [TensorFlow Playground](https://playground.tensorflow.org/) | 交互 | 浏览器里拖拽搭一个小神经网络，直观感受隐藏层、激活函数、学习率如何影响决策边界（配合 Day 050） |
| 🆕 [Deep Learning（Goodfellow, Bengio & Courville）](https://www.deeplearningbook.org/) | 📖 | 经典教材，免费在线阅读；第 7 章 Regularization 系统讲解各类正则化（配合 Day 054） |
| 🆕 [PyTorch 文档：Reproducibility](https://pytorch.org/docs/stable/notes/randomness.html) | 📖 | 随机源、确定性算法与可复现设置的官方说明（配合 Day 055） |

## Transformer 与大语言模型

| 资源 | 形式 | 说明 |
|---|---|---|
| [The Illustrated Transformer（Jay Alammar）](https://jalammar.github.io/illustrated-transformer/) | 博客 | 图解 Transformer 经典 |
| ⭐🇨🇳 [李宏毅 机器学习 2025](https://speech.ee.ntu.edu.tw/~hylee/ml/2025-spring.php) | 🎓📹 | 生成式 AI 时代版本：LLM 原理、AI Agent、微调、扩散 |
| ⭐ [Hugging Face LLM Course](https://huggingface.co/learn/llm-course) | 🎓💻 | Transformers 生态实战，部分章节有中文 |
| [Hugging Face Agents Course](https://huggingface.co/learn/agents-course) | 🎓💻 | 智能体入门 |
| [Andrej Karpathy 的 YouTube 频道](https://www.youtube.com/@AndrejKarpathy) | 📹 | 《Deep Dive into LLMs like ChatGPT》（2025）等 |
| [nanoGPT](https://github.com/karpathy/nanoGPT) | 💻 | 最简 GPT 训练代码 |
| 🇨🇳 [Prompt Engineering Guide](https://www.promptingguide.ai/) | 📖 | 提示工程指南，有中文版 |

## 图神经网络与几何深度学习

| 资源 | 形式 | 说明 |
|---|---|---|
| ⭐ [Stanford CS224W: Machine Learning with Graphs](https://web.stanford.edu/class/cs224w/) | 🎓📹 | Jure Leskovec；YouTube 有完整录像 |
| [A Gentle Introduction to Graph Neural Networks（Distill）](https://distill.pub/2021/gnn-intro/) | 交互 | 可视化入门 |
| ⭐ [Geometric Deep Learning（Bronstein 等）](https://geometricdeeplearning.com/) | 📖📹 | 用对称性统一 CNN、GNN、Transformer；含课程录像 |
| [PyTorch Geometric（PyG）](https://pytorch-geometric.readthedocs.io/) | 📖💻 | 最常用的 GNN 库 |
| [e3nn](https://e3nn.org/) | 📖💻 | E(3) 等变网络库与教程 |

## 生成模型

| 资源 | 形式 | 说明 |
|---|---|---|
| ⭐🆕 [MIT 6.S184 Introduction to Flow Matching and Diffusion Models（2026）](https://diffusion.csail.mit.edu/) | 🎓📹💻 | 讲义（[arXiv:2506.02070](https://arxiv.org/abs/2506.02070)）+ Colab 实验；2026 版新增离散扩散，课程面向图像、视频、蛋白结构等连续数据 |
| [Stanford CS236 Deep Generative Models](https://deepgenerativemodels.github.io/) | 🎓 | 系统的生成模型课程 |
| [What are Diffusion Models?（Lilian Weng）](https://lilianweng.github.io/posts/2021-07-11-diffusion-models/) | 博客 | 扩散模型数学推导 |
| [Flow Matching Guide and Code（Lipman et al. 2024）](https://arxiv.org/abs/2412.06264) | 📄💻 | Meta 的流匹配教程与代码 |
| [UDL 第 14–18 章](https://udlbook.github.io/udlbook/) | 📖 | VAE、GAN、流、扩散的统一讲解 |

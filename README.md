<a href="https://github.com/7insidefragr/PhysicalAI-Engine">
  <picture>
    <source media="(max-width: 600px)" srcset="assets/physical-ai-cover-mobile.png">
    <img src="assets/physical-ai-cover.png" width="1200" alt="Physical AI · 物理系统的快速预测。图为开源引擎计算的三维溃坝粒子场，开闸后 0.80 秒。">
  </picture>
</a>

## 给定精度要求，物理预测可以有多快？

我开发 **PhysicalAI-Engine**，研究如何在有限的计算预算下预测物理系统的演化。数值求解器负责推进动力学，学习模型估计粗分辨率带来的偏差。对于波动问题，除了平均误差，我还关心波前何时抵达、首峰有多高。

### 开源研究 · 三维自由液面预测

首个公开基准采用 SPHERIC 三维溃坝实验。引擎在 GPU 上推进粒子运动，用学习模型修正局部水位，预测结果与下游、水库内两处探针的实测记录逐时对照。封面取自本项目在开闸后 0.80 秒的模拟，展示 13,365 个流体粒子的空间分布。

在留作验证的水深工况上，开启修正后，两个探针的合并水位误差从 **6.05 cm 降至 4.42 cm**，预测 2 秒物理过程的耗时从 **5.27 s 增至 5.50 s**。数据为同一张 RTX 4080 SUPER 上三次运行的中位数。

[查看引擎与模型权重](https://github.com/7insidefragr/PhysicalAI-Engine) · [查看实验水位曲线](https://github.com/7insidefragr/PhysicalAI-Engine/blob/main/benchmarks/test02/water-level.png) · [复现实验](https://github.com/7insidefragr/PhysicalAI-Engine/blob/main/benchmarks/reproduce.py)

<details>
<summary>写作与工具</summary>

我用中文写作，也给自己的写作过程做工具。喜欢读两份只差一句话的稿子，琢磨为什么有一份愿意再读一遍。

### 最近关心的事

- 一篇文章从两百字写到两千字，哪里需要多一个场景，哪里只需要删一句。
- 作者对一篇稿子的批注，换到下一篇还能不能用。

### 桌上常用

![Python](https://img.shields.io/badge/Python-23473b?logo=python&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-365747?logo=sqlite&logoColor=white)
![Markdown](https://img.shields.io/badge/Markdown-545649?logo=markdown&logoColor=white)
![Codex CLI](https://img.shields.io/badge/Codex_CLI-614b3e)

</details>

<details>
<summary>提交足迹</summary>

![根据 GitHub 贡献记录更新的动画](assets/contribution-snake.svg)

</details>

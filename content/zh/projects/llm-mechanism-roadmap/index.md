---
title: 大模型机制学习路线
date: '2026-11-26'
summary: 一条中英双语的学习路线，用于理解大语言模型的内部机制，从单个标量的反向传播讲到 activation patching，配有推导、练习与面试题库。
tags:
- LLM mechanisms
- Interpretability
- Learning
tech_stack:
- Python
- PyTorch
- Jupyter and Colab
- JSON
- GitHub Pages
status: Live
featured: true
weight: 3
links:
- type: live
  url: https://ankky-zhao.github.io/llm-mechanism-roadmap/
  label: 网站
- type: github
  url: https://github.com/Ankky-Zhao/llm-mechanism-roadmap
  label: 代码
---

路线采用总分结构。开篇阶段把一次生成从输入到输出完整走一遍，其后九个阶段逐段展开，依次涉及数学基础、Transformer 架构、分词与上下文、训练原理、推理与解码、模型与工具生态、应用模式、评估与负责任使用，以及可解释性。

全部 37 个模块都配有逐步推导，另有 114 道代码与推导练习，每个模块对应一个可在 Colab 打开的 notebook，并整理了面试中常被追问的“为什么”类问题及其解答。面试题库单独成篇，收录 43 道来自公开面经的题目，每题附有出处链接。

内容以 JSON 文件与页面分离存放，欢迎通过 Pull Request 提出修正与补充。

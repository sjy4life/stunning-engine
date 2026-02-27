---
title: Day-01 PyCharm + venv 项目跑通
categories:
  - daily
tags:
  - pycharm
  - env
  - debug
date: 2026-02-28 01:24:22
---

## 今日目标

- 在 PyCharm 中创建独立 Python 环境并跑通一个最小脚本。

## 完成内容

- 在项目目录创建并激活虚拟环境。
- 在 PyCharm 里把项目解释器切换到该虚拟环境。
- 安装必要依赖并验证命令可执行。
- 运行本地 Hexo 站点，确认可预览。

## 关键命令 / 代码

```bash
python -m venv .venv
.venv\Scripts\activate
python -m pip install -U pip
npm ci
npm run server
```

## 问题与修复

- **问题：** 环境装好后，命令在终端能跑，但在 IDE 中报找不到包。
- **原因判断：** PyCharm 解释器和终端激活环境不一致。
- **解决：** 在 `Settings -> Project -> Python Interpreter` 明确选中 `.venv`，并重启终端。

## 结果检查

- [x] 脚本 / 节点可端到端运行
- [x] 关键输出或指标已记录
- [x] 下一步任务明确

## 明日计划

- 练习一个 Python 文件读写脚本，并记录 1 个真实报错修复过程。
- 完成 YOLO 训练环境版本表（Python / torch / cuda / ultralytics）。

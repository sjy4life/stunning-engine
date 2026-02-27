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

- 完成博客系统搭建与 GitHub Pages 发布链路打通。

## 完成内容

- 在本地初始化 Hexo 博客并完成基础配置。
- 接入 GitHub Actions 自动部署到 GitHub Pages。
- 完成站点公开访问配置并验证部署成功。
- 新建每日打卡模板与学习方向栏目（Python/YOLO/ROS2）。

> 说明：本日主要是搭建日，操作由 AI 助手协助完成；后续 Day02 起以本人亲自实践为主，仅由助手做指导、润色与发布协助。

## 关键命令 / 代码

```bash
npx hexo-cli init .
npm ci
npm run server
npm run build
```

## 问题与修复

- **问题：** GitHub Actions 的 `Deploy Hexo to GitHub Pages` 首次失败。
- **原因判断：** 仓库未开启 GitHub Pages，导致 deploy 阶段创建部署失败（404）。
- **解决：** 在仓库 `Settings -> Pages` 启用 `Source: GitHub Actions`，随后重新触发工作流并成功。

## 结果检查

- [x] 脚本 / 节点可端到端运行
- [x] 关键输出或指标已记录
- [x] 下一步任务明确

## 明日计划

- 本人亲自完成 1 个 Python 文件读写练习并记录全过程。
- 提交 Day-02：至少包含 1 个真实报错、定位过程和修复结果。

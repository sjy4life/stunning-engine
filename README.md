# AI 学习博客（Hexo）

这个博客已经按“公开访问”方式配置好了：`GitHub Pages + GitHub Actions 自动部署`。

## 1）本地预览（适配 PyCharm）

1. 用 PyCharm 打开当前目录。
2. 打开 PyCharm 内置终端，执行：

```bash
npm ci
npm run server
```

3. 浏览器访问 `http://localhost:4000` 查看博客效果。

## 2）每天写作流程

创建当天文章：

```bash
npx hexo new post "day-01-pycharm-venv"
```

说明：文章会自动套用“每日打卡模板”（目标、问题、修复、结果等）。

本地预览：

```bash
npm run server
```

构建检查（发布前建议跑一次）：

```bash
npm run build
```

## 3）发布到 GitHub Pages（公开）

1. 在 GitHub 创建仓库（例如：`ai-learning-blog`）。
2. 把本项目推送到仓库 `main` 分支。
3. 打开仓库设置 `Settings -> Pages`，将 `Source` 设为 `GitHub Actions`。
4. 修改 `_config.yml` 里的 `url/root`：

```yml
url: https://你的GitHub用户名.github.io
root: /
```

如果仓库名不是 `<用户名>.github.io`，改成：

```yml
url: https://你的GitHub用户名.github.io
root: /你的仓库名/
```

5. 推送到 `main` 后会自动触发 `.github/workflows/pages.yml` 并发布站点。

## 4）建议分类与标签

- 分类：`daily`、`weekly-review`、`yolo`、`ros2`、`python`
- 标签：`pycharm`、`env`、`debug`、`dataset`、`training`、`deployment`

## 5）一条硬规则

每篇文章都至少包含：

- 可复现命令
- 1 个真实问题
- 对应解决方案

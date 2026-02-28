# pico-knowledge-base

一个面向个人/小团队的 **pico 知识库项目模板**，用于把碎片化知识沉淀为可检索、可维护、可发布的仓库。

## 项目目标

- 用最小成本搭建知识库仓库（文档优先）
- 支持本地编辑 + GitHub 版本管理 + GitHub Pages 发布
- 便于后续接入 AI 检索、自动分类、标签推荐

## 推荐仓库结构

```text
pico-knowledge-base/
├─ docs/                    # 知识内容（Markdown）
│  ├─ index.md              # 首页/导航
│  ├─ inbox/                # 临时收集区
│  ├─ topics/               # 主题知识
│  └─ references/           # 参考资料
├─ .github/workflows/       # 自动构建与发布
├─ App.tsx                  # 示例前端（可改为静态站点入口）
├─ metadata.json            # 项目元信息
└─ README.md
```

## 如何在 GitHub 上新建项目

### 方式一：网页创建（推荐）

1. 打开 GitHub，点击右上角 `+` → **New repository**。
2. 仓库名填写：`pico-knowledge-base`。
3. 选择 `Public` 或 `Private`。
4. 勾选 `Add a README file`（如果你想在线快速开始）。
5. 点击 **Create repository**。

### 方式二：使用 GitHub CLI

```bash
gh repo create pico-knowledge-base --public --clone
```

然后把当前项目内容推送到新仓库：

```bash
git remote add origin git@github.com:<your-name>/pico-knowledge-base.git
git branch -M main
git push -u origin main
```

## 本地运行

```bash
npm install
npm run dev
```

## 发布到 GitHub Pages

仓库已包含 GitHub Pages 工作流 `.github/workflows/deploy.yml`，推送到 `main` 分支后会自动构建并发布。

## 下一步建议

- 在 `docs/topics/` 建立你的核心领域目录（如 `ai/`、`product/`、`engineering/`）
- 为每篇笔记统一元数据（标题、标签、更新时间、来源）
- 增加搜索索引（例如本地 JSON 索引或后续接入向量检索）

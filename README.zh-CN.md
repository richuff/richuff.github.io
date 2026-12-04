[English](README.md) | 简体中文

# richuff.github.io

[richuff.top](https://richuff.top/) 背后的静态站点，一个分享前端、后端、Android 与 Unity 开发笔记和心得的个人博客。

## 关于

- 使用 [Hexo](https://hexo.io/) 7 与 Hingle 主题生成
- 文章按年份归档（`2024/`、`2025/`、`2026/`），并提供归档、分类、标签与客户端搜索索引
  （`search-index.json`）
- 本仓库保存的是由 GitHub Pages 托管的**发布产物**，Hexo 源项目单独维护

## 目录结构

| 路径 | 说明 |
| --- | --- |
| `index.html` | 首页 |
| `2024/`、`2025/`、`2026/` | 按年份归档的文章 |
| `archives/`、`categories/`、`tags/` | 归档页、分类页与标签页 |
| `page/` | 分页文章列表 |
| `static/`、`js/` | 主题资源、Mermaid 支持与站点脚本 |
| `search-index.json` | 预生成的客户端搜索索引 |

## 本地预览

站点是纯静态输出，在仓库根目录启动一个 HTTP 服务即可：

```bash
python -m http.server 8080
```

然后打开 <http://localhost:8080/>。

## 部署

`main` 分支由 GitHub Pages 托管，访问地址为 <https://richuff.top/>。

## 说明

这里的文件都是生成结果。内容变更请在 Hexo 源项目中修改后重新发布，不要直接手改生成的
HTML。

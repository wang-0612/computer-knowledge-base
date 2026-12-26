# 计算机相关技术知识库

个人计算机基础知识库，整理自培训课件并结合考核要点补充，涵盖 **Linux**、**Windows**、**数据库 / MySQL**、**Web 安全**、**计算机网络基础** 五大方向，适合入门学习与日常速查。

本站由 [Obsidian](https://obsidian.md/) 笔记通过 [Digital Garden 插件](https://github.com/oleeskild/Obsidian-Digital-Garden) 发布，静态站点由 [Eleventy](https://www.11ty.dev/) 构建。

## 内容结构

笔记位于 `src/site/notes/计算机相关技术知识库/`，按方向编号分目录：

| 目录 | 内容 |
| --- | --- |
| `01-Linux` | Linux 入门、基础命令、用户与权限、文件系统、vim、进程与服务 |
| `02-Windows` | Windows 概述、基础命令、findstr、进程管理 |
| `03-数据库` | 数据库基础概念、MySQL 入门与增删改查、SQL 注入常用命令 |
| `04-速查表` | Linux / Windows 命令、SQL、Burp Suite、信息收集、搜索语法等速查 |
| `05-Web安全` | 信息收集、Burp Suite、XSS、文件上传、暴力破解、Webshell 等 |
| `06-网络` | OSI 七层模型与 TCP/IP、HTTP 请求方法等网络基础 |
| `99-参考资料` | 原始课件索引，可对照原文 |

入口笔记是 `首页.md`，维护方式见同目录下的 `维护指南.md`。

## 如何新增或修改笔记

1. 在 Obsidian 中编辑笔记，给需要发布的笔记加上 `dg-publish: true`（Digital Garden 插件会自动处理 frontmatter）。
2. 通过 Digital Garden 插件的发布功能将笔记同步到本仓库。
3. 推送后由托管平台（Vercel / Netlify）自动构建部署。

> 注意：`src/site/notes/` 下的内容由插件同步生成，尽量不要直接在仓库里手改，以免下次同步时被覆盖。

## 本地开发

需要 Node.js 22.x。

```sh
npm install
npm run dev     # 本地预览（Eleventy + Sass 监听）
npm run build   # 构建静态站点到 dist/
npm test        # 运行测试
```

站点名称、主题、功能开关（搜索、文件树、关系图、反向链接等）通过 `.env` 配置，可参考 `.env.example`。`.env` 不要提交到仓库。

## 模板说明

本仓库基于 [Digital Garden 模板](https://github.com/oleeskild/digitalgarden)，模板文档见 [docs.forestry.md](https://docs.forestry.md/)。外观可通过 `src/site/styles/custom-style.scss` 中的 CSS 变量定制；插件位于 `src/plugins/`。

## 许可

站点代码遵循仓库内的 [LICENSE](LICENSE)；笔记内容为个人学习整理，仅供学习交流。

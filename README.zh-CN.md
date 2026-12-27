# Doco

> 📖 [English](README.md)

人与 Agent 的文档空间——一个把数据交回你手上的源码可见的富文本协同编辑器。块级稳定寻址、乐观并发、29 工具 MCP 服务器，让 AI Agent 像内行一样安全读写你的知识库；实时协同、知识库管理、文本绘图、电子表格与多格式导出一应俱全。

![](docs/assets/readme/product-editor.png)

## 特性

### 编辑体验

- **富文本编辑**：标题、列表、引用、任务列表、代码块（语法高亮）、表格、图片、链接、文字样式等
- **`/` 斜杠命令**：输入 `/` 弹出命令面板，支持中文拼音缩写模糊搜索——`lct` 插入流程图，`dmk` 插入代码块
- **浮动工具栏**：选中文字自动弹出，格式化操作触手可及
- **块级拖拽**：悬停段落左侧显示拖拽手柄，像搭积木一样调整内容顺序
- **长文折叠**：暂时不写的章节一键收起，折叠状态持久化
- **标题自动编号**：一键开启，H1~H4 按层级自动维护 `1.` `1.1` `1.1.1` 编号
- **键盘快捷键**：`⌥↑/↓` 移动段落、`⌘D` 复制块、`⌘⌥1/2/3/0` 切换标题级别

### 文本绘图

在文档中直接写 Mermaid 或 PlantUML 源码，图表自动渲染。双击编辑、全屏查看、拖拽缩放，告别 draw.io 的导出-导入-替换流程。

- **Mermaid**：流程图、时序图、类图、甘特图、状态图等
- **PlantUML**：时序图、类图、用例图、组件图等

### 电子表格

嵌入文档的完整电子表格引擎：
- 公式计算、单元格格式化
- 冻结表头、排序筛选
- 单元格合并/拆分
- CSV 导入导出

可以作为文档内容块嵌入，也可以独立全屏打开。

### 知识库管理

- 知识库 → 文件夹（可嵌套）→ 文档，三级结构
- 侧边栏拖拽排序、重命名、移动
- 知识库级 ZIP 导出（保留文件夹层级，图片一并打包）

### 协同编辑

基于 Yjs CRDT 算法，支持多人实时协同：
- 无需保存按钮，修改自动同步
- 断网不影响编辑（浏览器 IndexedDB 为主存储），恢复后自动合并差异
- 跨设备无缝切换：电脑写一半，手机接着写

### 导入 / 导出

| 格式 | 导入 | 导出 |
|------|------|------|
| Markdown | ✅ 粘贴 / 文件上传 | ✅ 单篇 & 知识库打包 |
| Word (DOCX) | ✅ | ✅ |
| PDF | ✅ | ✅ |
| HTML | ✅ | — |
| 微信公众号 | — | ✅（带主题预览） |
| 图片（文档内） | ✅（粘贴 / 拖拽） | ✅（ZIP 打包附带） |

### API

暴露完整的 REST API（OpenAPI 3.1 规范，Bearer Token 认证，ETag 版本控制）。把文档变成可编程的信息资产——脚本自动备份、Agent 整理知识库、发布流程中同步文档到博客。

API 文档页面内置于编辑器，打开即用。

## 技术栈

| 层 | 技术 |
|---|---|
| 前端框架 | React 18 + Vite + TypeScript |
| CSS | Tailwind CSS v4 |
| 编辑器 | Tiptap v3（ProseMirror） |
| 协同算法 | Yjs (CRDT) + Hocuspocus |
| 图表 | Mermaid + PlantUML |
| 后端 | Node.js + Express + Hocuspocus Server |
| 数据库 | better-sqlite3（SQLite，WAL 模式） |
| UI 组件 | Radix UI、Lucide React、Tippy.js |

## 快速开始

### 环境要求

- Node.js >= 22
- pnpm

### 安装与启动

```bash
# 安装前端依赖
pnpm install

# 安装后端依赖
cd backend && npm install && cd ..

# 启动前端开发服务器（Vite，默认 :5173）
pnpm run dev

# 另开终端，启动后端（Express + WebSocket，默认 :8000）
cd backend
npm run dev
```

前端启动后访问 `http://localhost:5173`，会自动连接后端 WebSocket 服务。

## Docker 部署（推荐）

完整自托管包包含 Caddy 前端、Node.js 协同后端、SQLite 持久化数据卷、健康检查和 WebSocket 同源代理。公开镜像同时支持 `linux/amd64` 和 `linux/arm64`。

```bash
git clone https://github.com/songofhawk/doco.git
cd doco
cp .env.docker.example .env.docker

# 先检查 .env.docker，再使用 Docker Hub 预构建镜像启动
docker compose --env-file .env.docker up -d

# 验证服务
docker compose --env-file .env.docker ps
curl --fail http://localhost:8080/healthz
```

默认访问 `http://localhost:8080`。请在 `.env.docker` 中按实际环境配置 `ALLOWED_ORIGINS`、`COOKIE_SECURE`、Google OAuth 和 SMTP。这些配置只在容器启动时注入，不会写入镜像；应用数据保存在 `doco-data` 命名卷中。

Docker Hub：[`songofhawkg/doco-frontend`](https://hub.docker.com/r/songofhawkg/doco-frontend) · [`songofhawkg/doco-backend`](https://hub.docker.com/r/songofhawkg/doco-backend)

如果需要从当前源码自行构建：

```bash
docker compose --env-file .env.docker up -d --build
```

完整配置、HTTPS、日志、备份、恢复和升级方式见 [Docker 部署说明](docs/Docker部署.md)。除非明确要删除数据库和附件，否则不要执行 `docker compose down -v`。

## 手动构建与部署

```bash
# 前端构建
pnpm run build          # 产物 → dist/
pnpm run deploy         # 部署到 Cloudflare Pages

# 后端部署
cd backend
npm start               # 生产环境启动
```

## 项目结构

```
doco/
├── src/
│   ├── main.tsx                      # 应用入口
│   ├── App.tsx                       # 根组件，路由管理，导入/导出
│   ├── components/
│   │   └── Sidebar.tsx               # 知识库侧边栏（文档树管理）
│   └── editor/                       # 编辑器模块
│       ├── index.ts                  # 入口，导出 DocoEditor 组件
│       ├── DocoEditor.tsx            # 编辑器主组件（Yjs/Hocuspocus 初始化、扩展注册）
│       ├── types.ts                  # DocoEditor Props/Ref 类型定义
│       └── components/
│           ├── BubbleMenu.tsx        # 选区浮动工具栏
│           ├── BlockHandle.tsx       # 块级拖拽手柄
│           ├── SlashCommand.ts       # / 命令面板
│           ├── CommandList.tsx       # 命令面板 UI
│           ├── suggestions.ts        # 命令菜单数据
│           ├── CollapseExtension.ts  # 块折叠扩展
│           ├── DocSettings.tsx       # 文档设置（标题编号、背景色）
│           ├── MermaidBlock.ts       # Mermaid 节点定义
│           ├── MermaidComponent.tsx  # Mermaid 渲染组件
│           ├── PlantUMLBlock.ts      # PlantUML 节点定义
│           ├── PlantUMLComponent.tsx # PlantUML 渲染组件
│           ├── CalloutBlock.ts       # Callout 块定义
│           ├── CalloutComponent.tsx  # Callout 渲染组件
│           ├── SpreadsheetBlock.ts   # 电子表格节点定义
│           ├── SpreadsheetComponent.tsx  # 电子表格渲染组件
│           ├── spreadsheetEngine.ts  # 电子表格计算引擎
│           ├── WeChatExportDialog.tsx # 微信公众号导出
│           ├── KeyboardShortcuts.ts  # 键盘快捷键
│           ├── TableOfContents.tsx   # 目录
│           ├── CodeBlockComponent.tsx # 代码块（高亮 + 复制）
│           └── ImageComponent.tsx    # 图片渲染
├── backend/
│   ├── server.js                     # 入口：Express + Hocuspocus + 导出路由
│   ├── database.js                   # better-sqlite3 初始化与建表
│   ├── api.js                        # 知识库/文件夹/文档 REST API
│   ├── auth.js                       # 认证（OAuth + 邮箱 + API Token）
│   ├── markdown.js                   # YDoc → Markdown 服务端导出
│   ├── permissions.js                # 权限管理
│   ├── quota.js                      # 配额管理
│   ├── openapi.js                    # OpenAPI 规范定义
│   └── tests/                        # 后端测试
└── docs/                             # 设计文档与方案
```

## 独立纯前端组件

编辑器核心已作为 [`doco-text-editor`](https://www.npmjs.com/package/doco-text-editor) 发布到 npm。它包含 Doco 完整的编辑能力和内置样式，但不依赖 Doco 账号、REST API、协同服务或 IndexedDB。内容保存在内存、浏览器、本项目后端，还是 ClickUp 等外部系统，完全由宿主应用决定。

```bash
npm install doco-text-editor
```

```tsx
import { useRef } from 'react'
import {
  DocoTextEditor,
  type DocoTextEditorRef,
} from 'doco-text-editor'
import 'doco-text-editor/style.css'

const editorRef = useRef<DocoTextEditorRef>(null)

<DocoTextEditor
  ref={editorRef}
  defaultValue="# 浏览器里的草稿"
  format="markdown"
  onChange={({ steps }) => {
    // 只包含本次事务实际修改的 ProseMirror 增量步骤。
    queueIncrementalChanges(steps)
  }}
/>

// 仅在需要时读取指定格式的完整文档。
const json = editorRef.current?.getContent('tiptap-json')
const markdown = editorRef.current?.getContent('markdown')
const html = editorRef.current?.getContent('html')
const text = editorRef.current?.getContent('text')
```

组件支持标题、行内格式、引用、无序/有序/任务列表、代码块、图片、表格、高亮块、Mermaid、可选 PlantUML 渲染和嵌入式电子表格。完整 API 与接入说明见 [`src/editor/README.md`](src/editor/README.md)。

## 完整 Doco 编辑器组件用法

```tsx
import { DocoEditor } from './editor'
import type { DocoEditorRef } from './editor/types'

const editorRef = useRef<DocoEditorRef>(null)

<DocoEditor
  ref={editorRef}
  docId="doc-001"
  userId="user-001"
  collaboration={{
    websocketUrl: 'ws://localhost:8000',
  }}
  onTitleChange={(docId, title) => console.log('标题变更:', title)}
  placeholder="开始写作…"
/>

{/* 通过 ref 调用导出方法 */}
<button onClick={() => editorRef.current?.exportMarkdown()}>导出 MD</button>
```

## 协同编辑架构

```
前端 IndexedDB (y-indexeddb)  ← 本地主存储
       ↕
前端 Y.Doc  ← @hocuspocus/provider (WebSocket)
       ↕  Yjs 二进制增量消息
后端 @hocuspocus/server  →  SQLite ydoc_state（每文档一行合并快照）
```

- 浏览器 IndexedDB 是主存储，后端快照为辅助。后端缺失时在前端打开文档即可自动回传补全。
- 断网不影响编辑，网络恢复后自动同步差异。
- 协同光标：框架支持，当前未默认启用。

## Markdown 导出

单文档和知识库打包均支持 Markdown 导出，由服务端从 YDoc 实时生成：

```bash
# 单文档导出
curl http://localhost:8000/api/docs/{id}/export.md

# 知识库 ZIP 打包
curl http://localhost:8000/api/kb/{id}/export.zip
```

前端自定义节点（Mermaid、PlantUML、Callout 等）在 `backend/markdown.js` 中有对应的序列化规则。新增自定义节点时需同步更新。

## License

[MIT + No Capture (MITNC-1.1)](LICENSE)

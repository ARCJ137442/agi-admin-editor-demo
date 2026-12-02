# AGI Wiki 内容工作台 · 静态界面演示

这是 [`exomind-team/agi-society-cn`](https://github.com/exomind-team/agi-society-cn) 的 `tools/admin-editor/admin-editor-demo.html` 的静态托管版本，源码基线 `main@392e4362d51da8659294ab3b5eede5a1309cc402`。

## 这是什么

- **纯前端、内存态的界面演示**：可以点选页面、编辑文字、查看变化、阅读预览、切换模拟审核角色。
- 所有修改只在当前页面内存；**刷新即重置**；没有服务器、没有持久化、没有真实账号/角色/审计。
- 页面不挂常驻免责横幅；只在**实际使用保存、发布、审核、同步**时，按动作渐进提示“这是前端演示/不会上线”。

## 前后端分离

- 本仓库只托管**前端**，用于验证界面、交互和状态呈现；不包含 Node 服务、文件系统或 Git 内容库。
- 真实服务端在 **ARC-02 内网**另行部署（仅 EasyTier 内网，不公开地址），负责草稿、正式版本、审核状态与历史。
- 前端演示中的“保存/发布/审核”只改当前页面内存；真实服务端的同类操作才写 ARC-02 的本地内容仓库。

## 这不是什么

- 不是真实的服务端编辑器，不是生产 CMS；
- 不是真实审核（角色切换只是页面模拟，不做身份认证）；
- 不连接 ARC-02 内网服务，不发布官网，不写任何仓库；
- 不能用来处理真实内容或真实用户数据。

## 真实服务端演示

已在 ARC-02 内网部署两份隔离实例（仅 EasyTier 内网，不公开地址）：

- 审核流程演示；
- 真实夹具文字编辑。

浏览器自动化（Playwright + Chromium）对服务端实例跑了完整人工流程：**55/55 通过**（审核流程 28/28 + 真实夹具 27/27），覆盖草稿、刷新恢复、提交审核、退回并保留原因、重提、批准、确认正式版本、历史/状态、双标签冲突、IME 组合态、窄屏布局、控制台/HTTP 错误检查。证据见 [`qa/`](qa/)：

- 审核流程：[`qa/arc02-browser-report.json`](qa/arc02-browser-report.json)、[`qa/arc02-browser-qa.log`](qa/arc02-browser-qa.log)、截图 `qa/arc02-qa-01-pending-review.png` … `05-narrow`
- 真实夹具：[`qa/plain/browser-qa-report.json`](qa/plain/browser-qa-report.json)、[`qa/plain/browser-qa.log`](qa/plain/browser-qa.log)、截图 `qa/plain/01-edited-dirty.png` … `11-narrow-layout`

> 这些截图来自 **ARC-02 服务端实例**，不是这个静态页；放在这里仅作流程证据。

## 来源与边界

- 静态文件：`admin-editor-demo.html`（`main@392e436` 版本），不含外部脚本/样式依赖。
- 本仓库只含界面演示与 QA 证据；不含凭据、真实用户数据、生产配置或内网地址。
- 正式仓库与维护文档：<https://github.com/exomind-team/agi-society-cn>。

## 本地打开

直接打开 `index.html`（外层有静态演示说明 + iframe），或单独打开 `admin-editor-demo.html`。

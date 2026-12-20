# AGI Wiki 内容工作台 · GitHub Pages 静态演示

这里直接展示 [`exomind-team/agi-society-cn`](https://github.com/exomind-team/agi-society-cn) 的在线编辑器界面原型。根目录打开当前候选；以提交号命名的历史快照保留在 [`previews/`](previews/) 中。

## 当前候选

- 源码：`exomind-team/agi-society-cn@4414502e1913cfbd5d6a7cc48442434ca6b66e6f`，分支 `feat/admin-editor-v2`。
- 当前静态文件：[打开演示](admin-editor-demo.html)；[源码提交、SHA-256 与边界 manifest](previews/admin-editor-v2-4414502.manifest.txt)。
- 不含服务器/API、真实账号或审核权限；刷新会重置页面内编辑状态，也不写入浏览器存储。
- “保存”“审核”“确认版本”仅演示界面状态，不代表真实内容库写入、真实审核或官网发布。

## 验证范围

- 源码仓库自动化测试：126/126 通过。
- 隔离的 loopback Git 内容库 + ego 浏览器：审核模拟与固定文字夹具两条回归均通过，含历史恢复、冲突 409、输入保留、重开及窄屏流程。
- 静态页面探针确认演示不读写 localStorage/sessionStorage，明确放弃后页面文字不会复活。

这些检查验证本机原型和静态演示行为，不证明生产权限、真实多人审核、托管 CDN 缓存、腾讯云部署或官网内容已经更新。详情见同名预览制品旁的 SHA-256 manifest 和运维工作区的隔离回归报告。

## 本地打开

直接打开 `index.html`，或单独打开 `admin-editor-demo.html`。

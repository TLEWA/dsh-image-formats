# AGENTS.md

本仓库是一个 DSH 插件。开工前先读仓库的 `README.md`；通用流程与检查项看中心仓的
[PROCESS.md](https://github.com/TLEWA/dsh-plugin-ci/blob/v1/PROCESS.md) 与
[docs/gates.md](https://github.com/TLEWA/dsh-plugin-ci/blob/v1/docs/gates.md)。本文件只强调本类仓库
最容易出错的点。

## 插件的硬性约束

- `package.json` 必须有顶层 `engines.dsh`；写在 `dsh.engines.dsh` 会被忽略。
- `dsh.manifestVersion` 必须是 1，`dsh.bundle.patch` 必须指向真实存在的 `cordis.patch.yml`。
- `cordis.patch.yml` 里 `insert[].name` 必须等于包名；`id` 是用户可见的短名，不要随意改。
- `dsh.client.inject` 只允许 `@deepseek-ai/*`，裸模块名（如 `react`）不会被打包。本插件客户端
  没有模块依赖，因此不声明该字段。
- `lib/` 是直接运行的源码（本仓库没有构建步骤）；不要新增 build 步骤，也不要把 `lib/index.js`
  改成生成物。
- `package.json` 的 `scripts.prepublishOnly` 必须调用 `dsh-ci-gate --prepublish`；它拦截本机
  `npm publish`，不要删除或绕过。

## 本仓库专属

`dsh-image-formats` 由宿主和客户端两半组成，共用同一个包名。

### 宿主 `lib/index.js`

- 不改 `app.asar`，不新增运行时依赖；Sharp 从 DSH 安装包内按候选路径加载。
- 在 `agent/created` 里用 `agent.ctx.tools.register` 注册同名 `read_image`；agent 作用域会遮蔽
  全局工具。插件加载时已存在的 agent 也要补注册；重复注册必须靠 `WeakSet` 去重。
- 所有服务通过 `ctx.get('fs' | 'workingDirectory' | 'attachments' | 'llm' | 'agents')` 取，不能假设
  `ctx.fs` 等属性一定存在。
- 执行顺序是契约：参数校验 → 扩展名分类 → 附件白名单和路由能力检查 → 读文件 → 直通或转 PNG
  → `saveImage` → 返回 `{ path, image }` → `fs/observed`。不要让新分支抢在能力检查前面。
- 直接格式必须逐字节直通；只有 AVIF/TIFF/SVG 进入 Sharp。HEIC、JXL、PSD、相机 RAW 必须给出
  可操作的拒绝信息，不能静默回退。
- 输出 schema 的 `mediaType` 仍然只能是 PNG/JPEG/WebP/GIF；转换结果固定 `image/png`。
- 注册返回的 disposer 必须收集，并在 `ctx.effect` 清理时调用；插件卸载不能留下静默失效的旧工具。

### 客户端 `lib/client.js`

- 手写 `window.__ModuleLoader__.load({ id, factory })` 包装，无构建步骤；`factory` 内只导出
  `apply` / `inject` / `name`。
- 只拦截 AVIF（`image/avif` 或没有其他类型的 `.avif` 扩展名）。paste 带非空 `text/plain` 时
  必须放行，避免吞文字。
- 附件入口优先走宿主公开 slot `conversation.input.attachments`：从 owner props 取 `onAddFiles`，
  转换结果直接交给官方上传链路。该 slot 是单槽，注册即遮蔽宿主自带附件栏且无法公开重建，
  所以桥接只在槽位为空（`slots.entries(key).length === 0`）时挂载，出现其他注册者立即撤销。
- 上述条件不成立或旧宿主没有 slot 时，回退到 DOM 路径：写回 composer 的隐藏 file input 并派发
  冒泡的 `change`。不要调用私有上传函数；`[data-composer-card]` 只作为这条 fallback 存在的理由。
- slot 注册必须幂等，`dispose` 要清空回调、退订、注销条目；slot 抛错只 `console.warn`，不能让异常
  冒泡打断宿主输入框。
- 监听必须用 capture 并在 `ctx.effect` 里移除；重复 `apply` 先调用上一次的清理函数。
- 失败时保留原文件并 `console.warn`，不要让异常打断 composer 的其他文件。

## 每次改动

1. 从最新 main 开 `feat/` 或 `fix/` 分支。
2. 改代码、测试、双语文档与 CHANGELOG（同一个 PR）。
3. 本地跑 gate，全绿再 push；不要复制 gate 脚本，CI 会通过 `.ci` 运行中心仓的版本。
4. 开 PR 并按模板勾选；维护者审阅并明确批准当前提交，`ci / ci-ok` 与 `pr-guard / guard` 均通过且所需标签齐全后，默认由维护者合并。
   改 CI、AGENTS 或 PR 模板必须加 `ci-change`；`human-approved` 必须对应维护者对同一提交的真实批准。
   本次流程迁移仍按迁移前已生效的规则处理，由维护者亲自加所需标签并合并。
   仅当本仓在 `main` 生效的规则与实际采用的中心 [流程](https://github.com/TLEWA/dsh-plugin-ci/blob/v1/PROCESS.md) 均允许时，维护者才可按该流程分别委托代理代加标签或合并。每次授权必须指明仓库、PR 编号、完整 head SHA 和具体动作；授权加标签时还须写明标签名称。代理不得代为审阅或批准，也不得绕过保护。

```bash
npx --yes --package=github:TLEWA/dsh-plugin-ci#v1 dsh-ci-gate
npm test
```

## 发布

默认由维护者打版本 tag 触发 `release.yml`。仅当本仓和实际采用的中心规则均允许，且维护者在版本 PR 合并后另行明确授权指定仓库、版本、tag 和完整 `main` SHA 时，才可委托代理创建一次该 tag；仍由原有正式工作流发布。模型不得执行 `npm publish`、不得改版本号（除非在
`release/` 分支上且被明确要求）。

<!-- dsh-review-policy:v1:start -->
## Code Review Rules

- 用中文报告可证明的严重缺陷，写清触发条件、实际影响和最小相关代码位置；避免风格建议及重复 CI 已完成的机械检查。未返回审阅结果不表示通过。
- 检查宿主兼容性与用户数据边界：插件不得意外改变非目标请求、消息、配置或持久化数据；判断影响时遵守本仓明确记录的兼容例外。
- 检查异常、取消、卸载与重复初始化路径：钩子、监听器和共享状态应正确清理；失败回退不得造成重复执行、数据丢失或泄漏敏感信息。
- 审阅只发表意见。不得自动修复、添加人工批准标签、合并、改版本或发布；保留现有 CI 与人工批准流程。
<!-- dsh-review-policy:v1:end -->

### 本仓审阅重点

- 宿主：直接格式必须零转换；只有 AVIF/TIFF/SVG 进入 Sharp；能力检查失败时不得先读文件；卸载后
  agent 作用域不能残留旧工具。
- 客户端：只转换 AVIF；paste 带文字必须让行；转换后必须走官方 `intakeFiles`；失败保留原文件；
  重复加载不能叠加监听。

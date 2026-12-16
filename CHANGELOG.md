# 更新记录

本项目遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

## [0.1.3] - 2026-12-16

### 清理

- 优化请求的消息改为**无身份的 `RequestUserInput`**（只有 `role` 与 `content`），不再构造带
  `id: 'prompt-optimizer-user'` 与 `source: { kind: 'plugin', plugin: … }` 的持久 `Message`。
  DSH 0.3.0 的 `MessageSourceMap` 已没有共享的 `plugin` 来源类型（由各生产方自行声明 kind），
  而且这次调用是一次性旁路请求、不写入会话；按 `GenerateOptions` 的 `RequestUserInput` 形态发送
  才是正规写法。**运行时行为不变**：仍是一次性、不落会话的模型调用。

### 说明

- `dsh.client.inject` **保持裸包名**，没有改成 `<包名>/client`。该字段是**包名依赖边**
  （`WebBootEntry.inject`：`Package-name dependency edges`），客户端模块系统用它在
  `graphRows` 里按包名查找依赖；写成 `<包名>/client` 会查不到，依赖边失效、`inject` 落空。
  升级指南里的 `<包名>/client` 讲的是**代码导入 / 类型引用**的写法；本插件的 `client.js`
  只 `require('react')`，不导入任何 DSH 客户端包，`exports["./client"]` 自 0.1.0 起就已声明。

### 测试

- 新增断言：请求消息的键只有 `role`、`content`，不含 `id` / `source`。
- 新增断言：`dsh.client.inject` 的每一项都是裸包名，不得带 `/client` 子路径。
- 测试总数 19 → 21。

## [0.1.2] - 2026-11-22

### 修复

- **插件在 DSH 中无法启动**。报错「行 id 含特殊字符, 不支持写入补丁层」，
  插件能装上、但进不了配置树，随后连卸载也会失败。
  原因是 `cordis.patch.yml` 把行 `id` 写成了完整包名
  `@lklkuu/dsh-prompt-optimizer`；补丁层的行 `id` 必须是**简单标识符**，
  不接受 `@` 与 `/`。现在改为 `prompt-optimizer`。
- `name` 仍保留完整包名 `@lklkuu/dsh-prompt-optimizer`（DSH 靠它解析模块），
  两个字段的分工已在文件头注释里写清。

### 测试

- 新增第 4 层测试「补丁层」，4 条断言：行 id 必须是纯标识符（禁 `@`、`/`）、
  `name` 必须能解析到本包、scoped 包禁止把包名当 id、patch 至少插入一行。
- 已用 0.1.1 的原始 patch 内容回放验证：新测试确实失败（2 条），
  说明该 bug 不可能再静默发布。测试总数 15 → 19。

### 说明

- 前三层测试（纯函数 / host 接线 / 浏览器半模块）全绿也发现不了这个 bug，
  因为它们都不读补丁文件。这就是它被发出去的原因。

## [0.1.1] - 2026-11-15

### 修复

- 插件介绍页（详情页）此前总是显示英文 README，与界面语言无关。原因是包内没有声明
  `meta.detail`，DSH 只能回退到写死的 `README.md`；而 `README.zh.md` 不在它的候选名单里，
  永远不会被选中。
- 现在 `locale/en.json` 与 `locale/zh.json` 各自声明了 `meta`（`title` / `description` /
  `detail`），中文界面读 `docs/DETAIL.zh.md`，英文界面读 `docs/DETAIL.md`，日文等其它语言
  按 DSH 的语言回退链落到英文文档。

### 新增

- `docs/DETAIL.zh.md`（中文版详情文档），`docs/DETAIL.md` 改写为英文版，两份内容一一对应。
- `docs/preview.svg`（640×300，无文字、无脚本、无外部资源，明暗主题都可读），
  两张详情文档顶部各引用它一次。
- 插件列表里的名称与一句话说明改为随界面语言切换，不再显示裸包名。

## [0.1.0] - 2026-11-15

首个发布版本。

### 新增

- 对话框右侧新增「优化」按钮（`conversation.input.right` 槽位，`order: 12`），空草稿时禁用。
- 点击后用当前对话选中的模型改写草稿，结果直接写回输入框，并附「已优化 · 撤销」回退入口。
- 运行中可再次点击取消；150 秒超时自动中止并提示。
- 服务端路由 `POST /api/prompt-optimizer/optimize`，挂在 DSH 自己的 `/api` 认证挂载点上，
  做 405 / 415 / 400 输入守卫与统一错误信封。
- 中文与英文两套文案。
- 15 个离线测试，覆盖纯函数、host 接线、浏览器半模块加载与槽位注册。
- npm 包名 `@lklkuu/dsh-prompt-optimizer`（`dsh-prompt-optimizer` 已被他人占用），
  安装可用 `dsh plugin --profile desktop add @lklkuu/dsh-prompt-optimizer`。

### 说明

- 提示词采用 [linshenkx/prompt-optimizer](https://github.com/linshenkx/prompt-optimizer) 的
  `user-optimize/user-prompt-basic`（v2.0.0）模板，逐字引用。
- 插件骨架与槽位用法参考
  [seven282/oss-prompt-optimizer](https://github.com/seven282/oss-prompt-optimizer)、
  [@max-null/dsh-draft-polish](https://www.npmjs.com/package/@max-null/dsh-draft-polish)。
- 不引入任何运行时依赖，不存凭据，不开独立端口。

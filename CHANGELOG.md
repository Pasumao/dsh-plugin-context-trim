# Changelog

## 0.1.4 (2026-11-28)

- 兼容性复核：对照宿主 dsh `0.2.2-rc.5`（2026-11-28 实测）逐项复核本插件用到的全部宿主接缝——
  `ctx.skills.register/snapshot/get`、`ctx.tools.schemas/restrict`、`ctx.systemPrompt.section/context/assemble`、
  `ctx.agents.get/list` 与 `agent/created` 事件、`ctx.sessionQuery.listEvents/listSessions`、
  `webServer.register` 前缀路由（仍在 token 墙外、须自鉴权，插件已有回环 + Host 校验）、
  客户端 `conversation.input.left` 插槽与 `ctx.slots.inject`——全部仍存在且语义未变
  （rc.5 包 .d.ts 实证 + dev-kb 文档）；无破坏性变更，无需代码改动；
- 清理：从 `peerDependencies` 移除 `@deepseek-ai/cordis`（源码从未 import cordis；dsh 兼容闸门
  不检查该包的 peer，留着只会在全新 profile 安装时打印 peer 警告）；
- 文档：兼容性一节同步 0.2.2-rc.5 复核结论；安装命令改用通用 profile 占位符；修正英文 README 中
  dsh-notify 已过时的「托盘图标」描述（该插件 0.2.0 起移除托盘）与快速上手里已下架的示例插件名；
  重启措辞适配桌面端。

## 0.1.3 (2026-09-10)

- 安全：HTTP 路由加固——`remoteAddress` 为空不再放行；新增 `Host` 头校验
  （仅允许 127.0.0.1/localhost 且端口匹配）；请求体上限 2MB；
- 修复：`PUT /selection` 的 `markForced` 时序修正；
- 文档：配置与安全节同步加固描述。

## 0.1.2 (2026-09-07)

- 交互：点「应用」成功后自动关闭弹窗（状态点由轮询即时刷新）。
- 修复：重开弹窗时，会话选择与工作区默认模板被错误合并——会话里已恢复勾选的项会被
  默认模板重新标成未裁剪并自动展开其组。现与 host `store.effective()` 语义一致：
  per-session 记录存在则整体覆盖工作区默认。
- 改进：树表展开状态按工作区记忆到 localStorage（手动折叠跨开关保留）；有裁剪项的组
  仍强制展开以保证生效门控一眼可见；「重新加载」冲突恢复时清除该记忆回到默认视图。

## 0.1.1 (2026-09-06)

- 自诊断能力：/apply 路由返回模型实际收到的组装快照（lastAssembly：真实工具清单与段落名单）
  与影子注册成功计数，用于验证门控是否落地（被动观测，零干扰）。
- 修复：写盘串行队列覆盖直接持久化调用，杜绝并发 tmp 竞态。

## 0.1.0 (2026-09-06)

首个版本。

- 会话注入门控核心：按会话取消/恢复插件贡献的 skill、tool（含 MCP 工具）、
  系统提示词段落——以「会话级影子条目」压制（同名影子 skill `modelInvocable:false`、
  `tools.restrict({deny})` 逐工具、同名空文本 section/context），不改注册表原条目，
  agent 销毁自动还原，零跨会话影响。
- Web GUI：输入栏左下角「注入」按钮（状态点：绿=全量 / 橙=有裁剪 / 灰锁=已锁定，
  未锁定时以品牌强调色点亮）+ 树表弹窗：按插件聚合、三态勾选、锁定行跳过、
  关键能力取消确认、「全选 / 全不选」三态总控、token 粗估、弹窗可拖动/缩放、
  默认全部收缩（有裁剪项的组自动展开）、类型标识配色随主题自适应。
- 会话生命周期：已开始会话（persisted ≥1 step 事件）只读锁定，「强制更改」确认后
  解锁并热生效（下一 step 生效）；新会话（hero）不误判锁定。
- 工作区级「新会话默认模板」（存为默认 / 恢复默认加载模板），新会话自动套用。
- 稳定性：影子 skill 定义预取（含 content，避免 validateDefinition 拒绝）、
  应用幂等（generation token，重复应用先 dispose 上一代 fiber）、restrict 白名单化
  （未知名跳过 + 日志）、revision 乐观锁（409 冲突提示）、写盘全量串行队列、
  孤儿会话键淘汰、回环鉴权（localhost-only）。

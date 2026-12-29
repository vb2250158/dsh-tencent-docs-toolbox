# Changelog

## 0.1.9 (2026-12-29)

- 扩展兼容范围，新增 Schemastery 3.21.1-alpha.1。
- Add Schemastery 3.21.1-alpha.1 to the supported version ranges.

## 0.1.8 (2026-12-26)

- 安装清单增加对 Schemastery 3.20.2-alpha.4 的支持，原有版本范围保持不变。
- The manifest adds support for Schemastery 3.20.2-alpha.4 and retains the previous version ranges.

## 0.1.7 (2026-12-23)

- 插件安装清单新增 Schemastery 3.20.2-alpha.3，保留原版本范围。
- The plugin manifest now accepts Schemastery 3.20.2-alpha.3. Previous version ranges remain in the manifest.

## 0.1.6 — 2026-12-01

- Use the current DSH Web Host's authenticated owner identity for toolbox requests.
- 使用当前 DSH Web Host 已验证的所有者身份处理工具箱请求，修复面板状态接口返回 400。

## 0.1.5 — 2026-12-01

- Open sign-in from the toolbox or its settings. Enabling the bundle leaves other DSH pages alone.
- 在工具箱或插件设置中主动打开登录页，启用工具箱时不再弹出登录窗。

## 0.1.4 — 2026-11-12

- Fix blank toolbox, sign-in and settings panels by passing the selector required by DSH state hooks.
- 按 DSH 状态 Hook 的要求传入选择函数，修复工具箱、登录弹窗与设置页白屏。
- Cover the real selector calling convention and all three affected panels in React rendering regressions.
- React 回归测试覆盖实际选择函数调用方式与三个受影响界面。

## 0.1.3 — 2026-11-11

- Normalize generated dependency comment and notice whitespace while preserving the shared source snapshot.
- 规范构建产物中的依赖注释与许可证空白，保留共享源码快照。

## 0.1.2 — 2026-11-11

- Bundle the COS SDK with its dependency licenses to support DSH's package resolver when the SDK requests the npm `punycode/` module.
- 构建时打包 COS SDK 并附依赖许可证，兼容 DSH 对 npm `punycode/` 模块的解析。

## 0.1.1 — 2026-11-11

- Package the shared runtime from its fixed public commit with source hashes and its MIT license so installation follows DSH's registry-only subdependency policy.
- 共享运行库按固定公开提交随插件打包，附来源哈希与 MIT 许可证，符合 DSH 子依赖安装规则。

## Unreleased

### 中文

- 在 DSH 侧栏和设置页接入腾讯文档工具箱，提供 43 项操作和 5 项管理工具。
- 需要登录时自动打开 Chrome，验证后保存会话并关闭窗口，默认复用本机独立工具箱已保存的登录。
- 共用网页与 Agent 的文件和任务记录，显示实时积分、转写时长、明确无限量权益及文件限制。
- 通过 DSH owner 连接访问内嵌工具箱，按插件生命周期管理登录窗口、私有后端与注册项。

### English

- Add the Tencent Docs toolbox to the DSH sidebar and settings, with 43 operations and 5 management tools.
- Open Chrome when sign-in is required, validate and save the session, then close the window. Reuse an existing standalone toolbox sign-in by default.
- Share files and job records between the page and Agent, with live points, transcription time, explicit unlimited entitlements, and file limits.
- Serve the embedded toolbox through the DSH owner connection and manage login windows, the private backend, and registrations through the plugin lifecycle.

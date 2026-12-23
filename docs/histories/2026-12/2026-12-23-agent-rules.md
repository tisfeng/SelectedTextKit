## 2026-12-23 | 任务：适配 Easydict Agent 规则

- **Links:** [Easydict 远端基线](https://github.com/tisfeng/Easydict/tree/8675051878d10f7451244a57080f932469efb224)
- **Context:** Codex / GPT-6 / macOS 27.2.1 / Xcode 27.3

### 目标

统一任务路由和验证要求，保留 Swift Package 与示例工程的实际边界，移除 Claude 专用入口。

### 关键决策与变更

- 对照 Easydict 远端 dev 和本地 dev `2d2a5d01c`，纳入本地新增的文案语境和实际宽度检查。
- 改为按任务价值记录历史。此前每个产生差异的任务都需记录，本次按迁移前要求收尾。
- 以 SwiftPM 和示例工程命令验证库与应用，按取词风险检查系统权限、前台焦点和剪贴板恢复。
  不引入其他应用的脚本、发布流程、机器人身份或调试实例控制权限。
- 删除两个符号链接，保留根规则、受管 Skill、锁文件及本地权限配置。

### 验证

- 在仓库外省去共享方案，Xcode 仍列出 SelectedTextKit，示例工程关闭签名后通过
  `build-for-testing`。未运行测试或操作真实剪贴板，原共享方案保留。
- 构建仍有既有 Swift 警告，包括尾随闭包歧义和 AXSwift 导入问题。文档链接、锚点及差异格式已检查。

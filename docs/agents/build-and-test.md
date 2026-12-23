# 构建与测试

## 交付验证

- 在最终工作树上按变更范围验证，合入后复核受影响部分。所有变更执行[静态检查](#非-xcode-检查)。
- 库源码或包依赖变化先按 [SwiftPM 与环境边界](#swiftpm-与环境边界)验证库，再验证示例工程集成。
- 示例应用、测试、工程配置、依赖或运行时资源变化时运行 `build-for-testing`，检查退出码和原始日志。
  同一配置的成功 `test` 可覆盖这一步。交付目标为零项目警告，区分项目、第三方和工具链提示，报告遗留问题。
- 行为变化或缺陷修复运行相关测试，确认目标用例实际执行。构建、跳过用例或缺少系统权限均不能证明行为通过。
- 纯文档或构建图外脚本免跑 Xcode。脚本入口、参数或行为变化时另行验证对应路径。

## 问题复现与修复验证

1. 对齐报告中的库版本、宿主应用、macOS、权限、选区和策略顺序。渠道不明时优先按 Release 复现。
2. 用脱敏样本记录预期与实际结果，确认命中的策略、回退原因和副作用。必要时对比脱离调试器的表现，
   避免调试器抢焦点或改变时序。日志不保留真实选中文本或剪贴板内容。
3. 用最终产物在相同环境复测，核对返回值、相关回退路径和剪贴板恢复。分别说明用户反馈、本机复现、
   根因证据和未能验证的条件。

## 界面验证与截图

- 示例应用的可见界面或交互变化（含 PR 审查）使用本次构建从正常入口逐项实测。
  使用独立测试窗口和脱敏文本，隔离共享状态，不关闭用户实例或调试会话，不覆盖用户剪贴板。
  操作结束后恢复本次临时设置，只清理本任务启动的实例。
- 已有界面在相同输入、窗口尺寸和主题下采集修改前后截图。新界面附最终截图，时序问题可补录屏。
  脱敏材料保存在仓库外，交付时附上并说明场景和结果。修复后重新采集，受阻时列出缺口。

## 测试与验证原则

- 长期测试限核心取词逻辑、复杂状态、解析与并发边界、高风险回归及关键系统集成。
  优先复用已有 Swift Testing 用例。简单修改和局部 UI 默认不新增测试，一次性验证放仓库外并在结束时清理。
- 通过正常入口、真实小样本和轻量确定性输入验证结果、状态及事件顺序。性能单独测量，保留防挂起上限和超时行为测试。
- 重构时清理失效测试，不为测试增加生产分支、hook、注入点或放宽访问。禁止重型替身、网络拦截、
  外部服务或鉴权状态机模拟、运行时方法替换及私有反射。

## 测试目录与文件组织

- 测试目录按领域对应源码模块。当前 Swift 测试位于 `SelectedTextKitExampleTests/`，跨模块测试按主要业务归属放置。
- 每个测试文件聚焦一个主要被测类型或行为领域，且最多声明一个 `@Suite` 类型。职责混杂
  时按职责拆分 suite 和 fixture，并保留原有覆盖。
- 单文件使用的 helper 保持局部；同一领域共享的测试工具就近放置，跨目录复用的 fixture
  或工具放入 `SelectedTextKitExampleTests/Support/<Domain>/`，资源放入对应测试资源目录。
- 拆分测试时保留标签、actor 隔离、共享状态恢复和串行执行边界。独立 suite 的
  `.serialized` 不提供跨 suite 串行保证。
- 测试文件的工程引用同步见下节；现有目录按任务范围渐进调整。

## 工程文件与资源

`Sources/SelectedTextKit/` 由 SwiftPM 管理，通常无需工程引用。新增、移动或删除由 Xcode 管理的源码文件或运行时资源时，同步
`SelectedTextKitExample.xcodeproj/project.pbxproj` 中的 group、文件和 build phase 引用；测试文件同时同步
测试 target 的 Sources，删除文件不保留悬空引用。当前工程使用
`PBXFileSystemSynchronizedRootGroup` 管理部分目录，先确认文件是否已由同步目录纳入，只有传统
file reference/build phase 未覆盖时才补充工程引用。仓库治理 Markdown、
计划、history、skill、参考资料和 `docs/` 下的公共 Markdown 不需要工程引用；除非文档作为
运行时资源发布，否则不加入 build phase。

## Xcode 验证范围

- Debug 构建不覆盖 Release、Archive 或签名。涉及这些配置时单独验证。不修改共享签名配置来适配本机。
- 仅在同一工作树、最终源码、配置和测试计划一致时复用 `build-for-testing` 产物运行 `test-without-building`。
- 不要对同一 workspace 和 DerivedData 并发运行 `xcodebuild`。
- 默认使用 Xcode 的 DerivedData。只有失败证据指向权限、缓存损坏或 runner 状态时，才使用显式
  临时 DerivedData 重试；报告 fallback，并只删除本任务创建且未被使用的临时目录。

## 常用命令

```bash
# Build the app and tests
set -o pipefail
xcodebuild build-for-testing \
  -project SelectedTextKitExample.xcodeproj \
  -scheme SelectedTextKitExample | xcbeautify

# Test all tests
xcodebuild test \
  -project SelectedTextKitExample.xcodeproj \
  -scheme SelectedTextKitExample | xcbeautify

# Run a test suite after a compatible build-for-testing
xcodebuild test-without-building \
  -project SelectedTextKitExample.xcodeproj \
  -scheme SelectedTextKitExample \
  -only-testing:SelectedTextKitExampleTests/SelectedTextManagerTests | xcbeautify

# Run one test method after a compatible build-for-testing
xcodebuild test-without-building \
  -project SelectedTextKitExample.xcodeproj \
  -scheme SelectedTextKitExample \
  -only-testing:SelectedTextKitExampleTests/SelectedTextManagerTests/<testMethod> | xcbeautify
```

使用 `xcbeautify` 时启用 `pipefail`，保留 `xcodebuild` 的真实退出状态。默认命令不指定
DerivedData；仅在上节规定的 fallback 条件成立时，才改用以下形式：

```bash
# Fallback only when the default DerivedData is proven unusable
xcodebuild build-for-testing \
  -project SelectedTextKitExample.xcodeproj \
  -scheme SelectedTextKitExample \
  -derivedDataPath ~/Library/Developer/Xcode/DerivedData/SelectedTextKit-Temporary | xcbeautify
```

测试命令需要 fallback 时，在对应命令中添加相同的 `-derivedDataPath` 参数，不重复维护另一套
命令矩阵。

## SwiftPM 与环境边界

- 库源码变更使用 `swift build --target SelectedTextKit` 验证 SwiftPM target。
- `Package.swift` 没有 test target；`swift test` 不能替代示例工程中的测试。
- Accessibility、AppleScript、前台应用和剪贴板测试可能依赖系统权限、前台应用或真实剪贴板；记录这些环境依赖，不将环境缺口写成验证通过。

## 非 Xcode 检查

- 每次变更运行 `git diff --check`。
- 对变更的 JSON 数据运行 `jq -e .`。
- 对变更的 Shell 脚本运行 `bash -n`。
- 纯治理 Markdown 默认运行格式、相对链接、锚点和规则语义检查。
- Swift 源码变化时使用仓库已经配置的格式化工具；当前没有仓库级 formatter 配置，不凭空要求安装或运行工具，匹配周围代码风格。

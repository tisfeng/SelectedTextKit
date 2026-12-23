# AGENTS.md

SelectedTextKit 是通过 Accessibility、AppleScript、菜单和快捷键获取 macOS 选中文本的 Swift Package。
本文是 Agent 的唯一任务入口。按任务直接读取所需专题，详细规则只在对应文档维护。

## 任务模式

用户要求方案、分析、解释或评估时只读，不修改文件、Git 或外部服务。混合请求逐项判断授权。
用户要求修改、修复、更新或实现时按以下顺序执行。

1. **执行前**核对范围、禁止项、当前工作树和任务路由。遇到明显冲突说明原因，授权不明的部分保持只读。
2. **实现与验证**按[构建与测试](docs/agents/build-and-test.md)验证最终改动。
   涉及用户可见界面或交互时按[界面验证与截图](docs/agents/build-and-test.md#界面验证与截图)实测。
3. **审查**生产代码、复杂逻辑、跨模块或高风险变更。验证通过后使用 [review](.agents/skills/review/SKILL.md)，
   修复有效问题后重新验证和复审。纯文档及简单低风险变更可跳过。
4. **交付**按需收尾计划和历史记录。必要验证和审查通过后用 [git-commit](.agents/skills/git-commit/SKILL.md)
   创建本地提交。用户禁止提交或没有差异时跳过。

## 通用规则

- 用户限定的范围、顺序和禁止项优先。保留无关的已暂存、未暂存及未跟踪变更。
  合并、push、创建 PR、发布及其他外部写入均需明确授权。
- 默认用简体中文沟通和维护治理文档，已有公开文档保持原语言，源码注释使用英文。
  保留标识符、命令、品牌和固定输出原文。文档使用仓库相对路径，不提交本机绝对路径。
- 历史、设计和参考材料仅在当前任务明确采用时构成约束。普通任务不得改动受管 Skill 或其锁文件。
- 先报告实际结果，再说明证据、变更范围、未验证项和交付状态。因规则暂停时链接对应条款，
  区分明确要求与推断。标题、提交和 PR 描述准确说明行为变化。

## 任务路由

- 构建、测试、工程资源、问题复现与界面验收见[构建与测试](docs/agents/build-and-test.md)。
- Swift、API、界面实现和本地化见[编码规范](docs/agents/coding-guidelines.md)。
- 产品代码及模块边界见[架构总览](docs/architecture/overview.md)，长期设计决策见[设计文档](docs/design-docs/README.md)。
- 多阶段工作见[执行计划](docs/exec-plans/README.md)，重大决策、复杂排障、跨模块大改动或用户要求记录时
  见[任务历史](docs/histories/README.md)。
- 外部证据见[参考资料](docs/references/README.md)，公共用法和贡献说明见 [README](README.md)。
- 外部 Skill 与同步见[资产规则](docs/agents/skills.md)。使用具体 Skill 前读取其 `.agents/skills/<name>/SKILL.md`。
- 分支命名见[分支规范](.agents/skills/git-commit/references/branch-naming.md)。
- 本地工作树、提交、范围、文件或模块审查使用 [review](.agents/skills/review/SKILL.md)。
  GitHub PR 审查使用 [review-pr](.agents/skills/review-pr/SKILL.md)，默认不含修复、评论、批准、关闭或推送。
  创建或更新 PR 使用 [submit-pr](.agents/skills/submit-pr/SKILL.md)。
- OpenAI 开发工具优先查开发者文档 MCP，不可用时查官方网页并注明来源。运行时资源或外部契约以各自权威来源为准。

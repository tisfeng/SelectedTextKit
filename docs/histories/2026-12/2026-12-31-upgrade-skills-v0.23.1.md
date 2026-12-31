## 2026-12-31 | 任务：升级共享 Skill 至 v0.23.1

**Links:** [上游版本](https://github.com/tisfeng/skills/tree/v0.23.1)

### 用户请求

升级已受管的六个共享 Skill，核对 PR 模板的演示说明，保留其他依赖。

### 变更

- 使用 `skills@1.5.25` 同步六个版本引用并更新来源基线。仅 `submit-pr` 的内容和哈希变化。
- 同步内置模板、工作流、脚本及测试，覆盖自定义正文和已有 PR 的演示附件缺口提示。

### 设计意图

沿用上游完整快照。仓库没有独立的 GitHub 默认 PR 模板，无需在宿主文档重复演示要求。

### 验证

- 核对远端 tag 及其提交，逐目录比对上游快照，重算七个锁定哈希，确认 Claude 链接不变。
- 上游 `validate-skills.py` 通过。Python 3.12 运行四组 Skill 单测，共 23 项通过。

### 受影响文件

- `.agents/skills/submit-pr/`
- `skills-lock.json`
- `docs/agents/skills.md`
- 本记录

### 后续事项

- None

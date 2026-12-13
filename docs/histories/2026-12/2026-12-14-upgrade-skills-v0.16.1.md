## 2026-12-14 | 任务：升级共享 Skills 至 v0.16.1

**Links:** [上游版本](https://github.com/tisfeng/skills/tree/v0.16.1)

### 用户请求

将项目内六个共享 Skill 从 v0.16.0 升级至 v0.16.1，仅在本地提交。

### 变更

- 用 `skills@1.5.25` 按固定标签安装，更新锁文件和来源基线。
- 仅 `submit-pr` 的两份说明有内容变化，补充关联 Issue 核查、授权回帖和查重要求。

### 设计意图

保持项目快照与上游一致，保留独立依赖、符号链接及项目权限配置。

### 验证

- 六个目录与标签对应的提交逐文件一致，七个目录的哈希均与锁文件相符。
- 上游格式校验、10 项 Skill 单元测试、JSON 和空白检查通过。未涉及产品代码，未运行 Xcode 构建。

### 受影响文件

- `.agents/skills/submit-pr/SKILL.md`、`.agents/skills/submit-pr/references/workflow.md`
- `skills-lock.json`、`docs/agents/skills.md` 和本记录。

### 后续事项

无。

## 2026-12-13 | 任务：升级共享 Skills 至 v0.16.0

**Links:** [执行计划](../../exec-plans/completed/2026-12-13-upgrade-skills-v0.16.0.md)

### 用户请求

将项目依赖的共享 Skills 升至新发布版本。

### 变更

- 通过 `skills@1.5.25` 从 v0.6.3 升级到 v0.16.0，更新六个共享 Skill、锁文件和来源记录。将 `code-simplifier` 迁移为 `code-maintenance`。旧审查计划需重新采集线程指纹。

### 设计意图

使用固定标签和安装器保留可复现的离线快照，限定同步来源，避免影响其他资产。

### 验证

- 六个目录与 v0.16.0 的文件及锁定哈希一致，10 项 Skill 测试、文档链接、脚本语法、JSON 和 `git diff --check` 均通过。未修改运行时，未执行产品构建。
- 手动检查了旧名称迁移、来源记录与项目专属资产边界。

### 受影响文件

- `.agents/skills/ 下的六个受管目录`、`skills-lock.json`、`docs/agents/skills.md` 及本次计划和历史记录。

### 后续事项

- None

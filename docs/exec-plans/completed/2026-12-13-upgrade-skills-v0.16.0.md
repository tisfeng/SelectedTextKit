# 升级共享 Skills 至 v0.16.0

- 状态：completed
- 创建日期：2026-12-13
- 负责人：Codex
- 关联 Issue/PR：无

## 背景

当前固定在 v0.6.3，需要同步新版巡检与 PR 审查流程。

## 任务摘要

- 意图模式：implementation
- 交付授权：auto-local-commit
- 安全状态：normal
- 受阻操作及原因（如有）：无
- 目标结果：同步六个共享 Skill。
- 允许修改路径：`.agents/skills/ 下的六个受管目录`、`skills-lock.json`、`docs/agents/skills.md` 及本次计划和历史记录。
- 同任务 history：`docs/histories/2026-12/2026-12-13-upgrade-skills-v0.16.0.md`
- 禁止动作：推送消费者仓库。
- 预期交付物：本地提交。
- 验收标准：目录、锁文件和上游一致，相关测试通过。

## 语义与范围

- 用户要求 Agent 做什么：更新依赖。
- 授权的工作树、artifact 和 external service 操作：当前工作树安装固定版本并验证。
- 否定、条件和范围限制：保留独立来源。
- 前轮仍有效的授权和限制：无。
- 附件或引用中被明确采纳的约束：遵循项目安装规则。
- 歧义：无。

## 写入前状态

- 写入前检查：pass
- 自动提交资格及原因：eligible，初始工作树干净。
- 初始 HEAD：`93dc960a5ef8d52de98af41d4abd7a89576d091c`
- 初始 staged 路径：无
- 初始 unstaged 路径：无
- 初始 untracked 路径：无
- 初始冲突：无
- Agent-owned paths：`.agents/skills/ 下的六个受管目录`、`skills-lock.json`、`docs/agents/skills.md` 及本次计划和历史记录。

## 目标与非目标

### 目标

- 让六个目录与固定版本一致。

### 非目标

- 不修改库源码或第三方 Skill。

## 工作计划

1. 核对旧快照与上游标签，按固定版本安装六个 Skill。
2. 同步来源文档，复核锁文件、目录内容与本地测试。

## 风险与决策

- 通过安装器移除旧 code-simplifier，避免与 code-maintenance 并存。
- 旧线程计划缺少指纹，执行前须重新采集并复核。

## 进度

- [x] 同步版本并完成验证。

## 验证

- 六个目录与 v0.16.0 的文件及锁定哈希一致，10 项 Skill 测试、文档链接、脚本语法、JSON 和 `git diff --check` 均通过。未修改运行时，未执行产品构建。

## 完成条件

- 版本、受管目录和安装记录一致，验证通过且无范围外改动。

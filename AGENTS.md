# TutorPro Git 管理规范

## 正式基线

- GitHub 的 `main` 是唯一正式基线。开始或交接工作时，先检查 `git status --short --branch`、`git worktree list --porcelain` 和相关 PR，再获取远端状态并确认本地领先与落后的提交数。
- 从最新 `origin/main` 创建范围明确的任务分支。通过 PR 提交，记录范围、测试证据和合并后的验证结果。禁止强制推送、重写 `main` 历史和重复合并历史 PR。
- 合并前检查当前 PR 最新提交及其和最新 `main` 的组合。相关测试和 CI 必须通过，涉及业务行为的改动需有独立评审。合并后仅快进更新本地 `main`，核对 GitHub 与本地提交一致，并检查新基线的 CI。

## 分支与归档

- 根据 Git 提交祖先关系及 GitHub PR 的合并记录确认成果是否进入 `main`。对 squash 合并核对分支头、合并提交和 `main` 的祖先关系，对变更过的分支头单独检查新增提交。
- 清理前记录分支名、头提交、PR 或替代实现、独有成果的处置及恢复位置。保留仍在使用、PR 开放、用途不明或独有内容未确认的分支。
- 对确定退役但仍需保留历史或交付物的分支创建离线 Git bundle，校验完整性并实际恢复分支头验证。删除前重新检查 GitHub 分支头和 PR 状态。

## Worktree 与本地数据

- 创建前运行 `git worktree list --porcelain`。优先复用适合的现有 worktree。Codex 临时 worktree 使用托管位置，手动持久 worktree 使用 `C:/Users/LJJ2004/所有项目/90_Worktrees/TutorPro/<WorktreeName>`。
- 合并并完成验证后，将相关 worktree 列为清理候选。项目迁移导致链接失效时用 `git worktree repair` 修复注册关系，检查暂存区、工作区、未跟踪和忽略文件，并确认 IDE、终端、服务和代理会话均未使用该路径。
- 只有成果已合并或明确退役、无独有改动或重要文件且工作区不再使用时，才用 `git worktree remove` 移除。保留数据库、用户数据、恢复材料、测试证据和其他重要文件。禁止用 `--force` 整理目录或手动删除已注册 worktree。

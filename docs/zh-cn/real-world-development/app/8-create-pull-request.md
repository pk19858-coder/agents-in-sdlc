---
title: "第 8 课 - 创建并合并功能 PR"
description: "一起审查筛选功能、说明、技能更新、QA 配置和测试，然后创建 PR 并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

筛选功能实现、说明更新、技能更新、质量保证（QA）配置和测试都已保存在同一分支上。现在一起审查这些更改并创建拉取请求。你之前手动合并了星级评分拉取请求（PR）；这次将让 **Agent Merge** 管理流程。

> [!NOTE]
> 通常会将功能、说明更新、技能更新和 QA 智能体拆分到几个独立 PR 中。为简化本工作坊，我们在同一会话和分支中完成了整个筛选和质量工作流，并将所有更改放入这个 PR。

本课将：

- 了解 Agent Merge 及其如何自动化合并流程。
- 检查完整的功能 PR 和验证证据。
- 审查后授权 Agent Merge，并确认 PR 已合并。

## 场景

在筛选工作流中，你使用 Copilot 规划、实现并验证了一项功能。现在，Tailspin Toys 希望自动处理剩余 PR 工作，同时由开发者控制合并授权。

## 介绍 Agent Merge

**Agent Merge** 会自动处理 GitHub Copilot app 中合并拉取请求所需的剩余工作。启用后，应用会话会读取 PR 并处理阻止合并的问题，例如修复失败的持续集成（CI）检查、回复审查意见，以及在需要时变基；GitHub 允许后，它会合并 PR。此功能在后台运行，即使应用重启后仍会继续，并会在 PR 合并后自动关闭。

此前，你一直自行选择 **Merge pull request**。Agent Merge 可以代为处理这项工作，但要让它编辑代码或合并，仍需明确授权。授予合并权限前，请审查它允许执行的操作和已有更改。

## 使用 Agent Merge 管理 PR

代码已经全部创建并审查完毕，现在让 Agent Merge 管理 PR 流程。

1. 在智能体选择器中选择 **Default agent**。
2. 选择 **Create PR** 旁边的下拉列表。
3. 选择 **Agent Merge**。按钮会变为 **Agent Merge**。
4. 选择 **Agent Merge** 按钮，开始流程。仅在下拉列表中选择该选项不会启动它。

Agent Merge 流程会开始运行，并执行以下操作：

- 创建包含标题和说明的拉取请求。
- 如果会话从议题开始，会在 PR 正文中引用相关议题。
- 根据目标分支进行变基或处理潜在合并冲突。
- 监视 CI 流程，确保所有检查通过。
- 监视 PR 中其他开发者或 Copilot 代码审查的反馈，并修改代码以解决评论。
- 视设置情况，在所有检查成功后自动合并 PR。

接下来，让 Agent Merge 在所有检查通过后合并 PR！

5. 授予合并权限前，审查 PR 差异和验证证据。
6. 选择 **Agent Merge** 旁的下拉列表。
7. 确认 **Merge pull request** 旁有复选标记。
8. 明确要求智能体合并：

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. 跟进进度并处理报告的任何阻塞问题。继续前确认 PR 状态为 **Merged**；启用合并权限或智能体仍在运行都不能证明已完成合并。

> [!IMPORTANT]
> Agent Merge 不会绕过存储库保护措施或缺少的权限。继续前先解决这些阻塞问题。

## 总结与后续步骤

你自动化了开发流程的多个部分，包括生成代码、测试和验证代码，以及处理拉取请求。本课中，你：

- 了解了 Agent Merge 及其如何自动化合并流程。
- 检查了完整的功能 PR 和验证证据。
- 只在审查后授权 Agent Merge，并确认 PR 已合并。

接下来，[使用现有画布并创建分类画布][next-lesson]，探索使用智能体检查、规划和可视化工作的更多方式。

## 资源

- [使用 GitHub Copilot app 管理议题和拉取请求][managing-issues-prs]
- [关于 GitHub Copilot app][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app

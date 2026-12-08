---
title: "第 1 课 - 安装 GitHub Copilot app"
description: "安装 GitHub Copilot app，连接从模板创建的存储库，熟悉工作区并尝试快速聊天。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

**[GitHub Copilot app][about-copilot-app]** 是一款用于智能体驱动开发的桌面应用。它基于 GitHub Copilot CLI 构建，并与 GitHub 原生集成，因此存储库、分支和 CI 管道开箱即用。它适用于由你指挥多个智能体并行工作的流程——每个智能体在独立工作区中运行——而不是由你亲自完成所有工作，也适合自动化重复任务。Node.js 已安装，项目副本也已准备就绪，下一步是安装应用并连接存储库。

本课将：

- 安装 GitHub Copilot app 并登录。
- 从 GitHub 存储库将项目添加到应用。
- 熟悉工作区，包括模板自动创建的待办事项。
- 尝试快速聊天，了解应用本身。

## 场景

你的团队正在采用 AI 智能体处理不断增长的待办事项。Copilot app 将这些工作集中在一个地方：挑选议题、运行智能体、审查更改和合并拉取请求。本课会指导你完成安装和连接，并熟悉如何围绕项目开始对话。

> [!NOTE]
> 需要符合条件的 Copilot 计划：Copilot Free、Copilot Student 或任何付费计划（Pro、Pro+、Business 或 Enterprise）。如果使用 Copilot Business 或 Copilot Enterprise，管理员必须保持 **GitHub Copilot app** 策略启用。

## 安装和配置 GitHub Copilot app

要使用 GitHub Copilot app，首先需要安装它。该应用适用于 Windows、macOS 和 Linux。现在安装应用、进行身份验证，并将 Tailspin Toys 存储库添加到应用。

1. 在浏览器中打开 [GitHub Copilot app 下载页面][download-app]。
2. 下载适用于当前平台的应用，并按照下载页面上的说明安装。
3. 安装完成后打开应用。
4. 选择 **Sign in to GitHub**，然后按照提示使用 GitHub.com 或 GHE.com 账户登录。如果使用具有数据驻留的 GitHub Enterprise Cloud，请选择 **GitHub Enterprise Cloud**，并在提示时输入 `*.ghe.com` 主机名。

   如果使用 GitHub Enterprise Server，请先使用云账户完成入门流程。然后打开 **Settings**，选择 **Accounts**、**Add account** 和 **GitHub Enterprise Server**。按照[企业服务器登录指南][ghes-sign-in]中的说明，在浏览器中授权该应用。

5. 如果入门流程提供存储库选择，请选择从模板创建的 Tailspin Toys 存储库。也可以跳过存储库选择，在入门流程结束后再添加项目。
6. 按提示选择主题，然后完成入门流程。
7. 在侧边栏的 **Sessions** 下查找存储库。如果已经列出，无需再次添加。
8. 如果尚未连接存储库，选择 **Sessions** 旁的 **+** 创建新会话，然后选择 **Add GitHub repository**。输入先决条件课程中记录的所有者和存储库名称。
9. 确认存储库显示在侧边栏中。此处采用的布局会将 `tailspin-toys` 等存储库文件夹归在 **Sessions** 下，每个存储库下面再列出各个会话。

## 熟悉工作区

项目连接后，花些时间了解界面。应用在侧边栏中组织了几个区域：

- **New**：在此开始与 Copilot 的新聊天会话。
- **Pull requests**：通过应用的 GitHub 原生集成查看拉取请求。可以浏览和筛选 PR、检查 CI 状态并审查 PR，无需离开应用。
- **Issues**：同样通过集成查看议题。可以浏览和筛选议题，也可以从议题开始会话。
- **Automations**：保存按计划或按需运行的智能体任务。适合管理待办列表、定期项目维护或其他希望委派的繁琐工作。总结课程会将其作为后续学习内容，而不是新增一项工作坊练习。
- **Customize**：添加 MCP 服务器、插件、技能和其他组件，扩展 Copilot app 的功能。之后会在此配置 Playwright MCP。
- **Chats**：用于提问和头脑风暴的轻量级对话，不需要独立分支或工作区。开始首次聊天后，此区域会显示。如果未显示，选择 **Sessions** 旁的 **+** 开始第一次聊天。
- **Sessions**：按存储库文件夹组织智能体会话。选择存储库名称（例如 `tailspin-toys`）可打开存储库视图；选择其下的会话可返回对应对话。每个会话都在独立工作区运行，因此可以同时运行多个会话而不会互相干扰。添加星级评分时会开始第一个会话。

在学习工作坊的过程中，你会逐步了解工作区！

> [!TIP]
> 遇到疑问时，可以询问 Copilot！如果不确定如何操作或某项功能是否可用，请直接询问 Copilot，它会帮助你找到方法。

### 查找已填充的待办事项

几乎每个项目都有待办事项，Tailspin Toys 也不例外。现在查看创建模板时自动生成的待办事项。

1. 在侧边栏 **Sessions** 下，选择 Tailspin Toys 存储库文件夹，而不是其下的单个会话。然后在存储库顶部导航中选择 **Issues**。
2. 按标题查找以下议题，不要假定其议题编号固定：

   - Allow users to filter games by category and publisher
   - Update our repository coding standards

3. 选择议题阅读详情。每个议题也都可以作为智能体会话的起点。完成一个快速的首次更改后，将从筛选议题开始。

> [!NOTE]
> **Issues** 和 **Pull requests** 中的列表会自动筛选，只显示已添加到 Copilot app 的存储库中的事项。若要查看其他存储库中的工作项，请将那些存储库添加到应用。

## 尝试快速聊天

熟悉应用的一个好方法是用它了解*应用本身*。**快速聊天**正适合这种用途。快速聊天可让你提问或头脑风暴，无需创建分支或工作树，非常适合快速、一次性的问题，无需创建会话。

1. 在侧边栏 **Chats** 旁选择 **+**，开始新聊天。如果 **Chats** 尚未显示，选择 **Sessions** 旁的 **+** 开始第一次聊天；之后 **Chats** 区域就会出现。
2. 询问应用自己的会话如何工作：

   ```plaintext
   How does the GitHub Copilot app use worktrees?
   ```

3. 在对话视图中阅读回复。你会了解到，每个会话都在自己的隔离 Git 工作树中运行，因此可以并行运行多个智能体而不会互相干扰。你可以随时继续对话或开始新聊天。

## 总结与后续步骤

恭喜！你已安装 GitHub Copilot app、连接项目并探索了工作区。你学会了：

- 安装应用并登录 GitHub。
- 从 GitHub 存储库添加项目。
- 熟悉工作区并在 **Issues** 中查找已填充的待办事项。
- 使用快速聊天提出一次性问题。

接下来，[启动第一个智能体会话][next-lesson]，让它在游戏卡片上显示星级评分。

## 资源

- [关于 GitHub Copilot app][about-copilot-app]
- [GitHub Copilot app 入门][getting-started]
- [在 GitHub Copilot app 中使用智能体会话][agent-sessions]

[next-lesson]: ../2-add-star-rating/
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app
[getting-started]: https://docs.github.com/copilot/how-tos/github-copilot-app/getting-started
[agent-sessions]: https://docs.github.com/copilot/how-tos/github-copilot-app/agent-sessions
[download-app]: https://gh.io/app
[ghes-sign-in]: https://docs.github.com/enterprise-server@3.22/copilot/copilot-on-ghes/sign-in-on-copilot-app

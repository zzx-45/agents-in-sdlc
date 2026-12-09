---
title: "练习 6 - 迭代改进 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
next: false
---

| [← 上一课：监控和管理智能体][previous-lesson] |
| :-- |

## 审查工作成果

在本实验中，你与 GitHub Copilot 协作完成了多项改进用户体验的任务。你使用智能体模式实现了客户端和服务器端筛选功能，通过 Playwright MCP 服务器在浏览器中手动测试更改，然后使用自定义智能体实现高对比度和浅色模式切换等无障碍功能，并在会话运行期间引导智能体扩展工作范围。现在可以发布本地更改，并像团队一样审查结果。

### 场景

生成式 AI 不会改变软件设计和 DevOps 的基本原则。Copilot 生成的内容仍然需要经过正式的审查流程。接下来，我们会从 codespace 推送无障碍更改、创建拉取请求，并在让团队其他成员参与之前仔细检查差异。

## 发布无障碍功能

你在[练习 4][exercise-4]和[练习 5][exercise-5]中使用无障碍自定义智能体实现的高对比度和浅色模式切换功能，已经作为提交保存在 codespace 中。现在将其推送到分支并创建拉取请求，让团队其他成员审查。

1. 返回 codespace。
2. 在 VS Code 中打开 **Source Control** 视图。
3. 确认无障碍更改已提交。如果练习 5 中仍有未提交的更改，现在请暂存并提交，使用类似 `Add high-contrast and light-mode toggles` 的描述性消息。
4. 选择 **Publish Branch** 发布分支（也可以使用 **...** 菜单 → **Push**）。
5. VS Code 会提示你在 github.com 上打开新分支。接受提示，或者手动前往存储库并在分支横幅中选择 **Compare & pull request**。
6. 设置清晰的标题（例如 `Add high-contrast and light-mode toggles`）和简短说明，总结实现内容及其目的。
7. 选择 **Create pull request**。
8. PR 创建后，选择 **Files changed** 选项卡，从头到尾审查工作。特别留意：
   - 用于切换模式的 UI 组件。
   - 用于保存用户偏好的本地存储。
   - 高对比度模式和浅色模式的 CSS 或样式更改。
   - 无障碍属性（ARIA 标签、键盘导航等）。
   - 管理模式切换的 JavaScript/TypeScript 代码。

9. 返回 **Conversation** 选项卡。
10. 如果有工作流等待批准，选择 **Approve and run workflows**。

    ![Approve and run workflows（批准并运行工作流）按钮](../../../_images/shared-approve-workflows.png)

11. 等待工作流完成。如果一切顺利，检查应该会通过。

> [!TIP]
> 想让其他人审查无障碍实现吗？可以在 PR 评论中提及 `@copilot`，并提出类似“审查此 PR，找出其他 WCAG 问题”或“提出键盘导航改进建议”的请求。Copilot 会启动新会话来处理评论。

## 可选练习 - 继续在本地探索

在 IDE 中与智能体迭代协作是一项技能，而掌握它的唯一方法就是反复练习。你可以在 VS Code 中开启以下后续会话：

- 在游戏详情页添加支持者兴趣表单。
- 在游戏列表页实现分页。
- 为 `src/lib/` 中的数据访问辅助函数添加输入验证和错误处理。
- 扩大无障碍智能体的工作范围，例如审查整个网站的键盘焦点顺序。

## 总结

恭喜你，已经完成 VS Code 练习！在本实验中，你：

- **使用 Playwright MCP 手动测试功能。**你添加了 Playwright MCP 服务器，并让 Copilot 操作浏览器，在创建拉取请求前验证筛选功能。
- **通过智能体模式协调跨栈更改。**在一个会话中实现了涉及客户端、服务器和测试的筛选功能。
- **使用自定义智能体。**你从智能体选择器中选择了专注于无障碍的自定义智能体，并观察它如何根据存储库要求实现高对比度模式。
- **管理并引导智能体会话。**你在线审查建议的更改、接受需要的更改，并通过浅色模式提示扩展会话工作。
- **通过拉取请求完成流程。**你发布了本地工作，并像团队一样从头到尾审查更改。

## 回顾和后续步骤

VS Code 练习到此结束，必做部分已完成，可以结束研讨会。

如果想进一步了解 Copilot 智能体功能，其他练习会通过不同界面介绍相关场景：

- 💻 **[CLI 练习](../../cli/)** — 在终端中交付两项经过审查的更改，体验 Plan 和 Autopilot 模式、技能、自定义 QA 智能体、Playwright MCP、Agent Merge，以及上下文感知的工作交接。
- ☁️ **[云智能体练习](../../cloud/)** — 重点了解如何分配议题给云智能体、通过智能体页面监控会话，以及异步迭代改进拉取请求。

你也可以继续扩展本次练习的成果。[awesome-copilot][awesome-copilot] 汇集了可在自己项目中采用的更多指令文件、自定义智能体和技能。

如果想尝试可选扩展，可以继续学习[可选：集成 Foundry][exercise-7]，使用 VS Code 和 Microsoft Foundry Toolkit 准备模型、部署 Backer Concierge 并将其连接到网站。

## 资源

- [GitHub Copilot][github-copilot]
- [VS Code 中的 Copilot Chat][copilot-chat-vscode]
- [使用智能体模式][agent-mode]

---

| [← 上一课：监控和管理智能体][previous-lesson] |
|:--|

[previous-lesson]: ../5-managing-agents/
[exercise-4]: ../4-custom-agents/
[exercise-5]: ../5-managing-agents/
[exercise-7]: ../7-foundry-toolkit/
[github-copilot]: https://github.com/features/copilot
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
[awesome-copilot]: https://github.com/github/awesome-copilot

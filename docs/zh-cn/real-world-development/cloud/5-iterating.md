---
title: "练习 5：迭代改进 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 审查工作成果

在本实验中，你与 GitHub Copilot 协作完成了多个改进用户体验和添加功能的任务：为代码添加文档、实现供设计团队迭代的相关游戏功能，以及添加高对比度和浅色模式切换等无障碍功能。现在让我们查看代码更改；必要时，也可以向 Copilot 提供反馈，进一步改进结果。

### 场景

正如前面多次强调的，生成式 AI 不会改变软件设计和 DevOps 的基本原则。我们始终需要审查生成的代码，并遵循正常的 DevOps 流程。接下来，在为团队其他成员启用审查前，先审查 GitHub Copilot 为文档、相关游戏功能和无障碍功能创建的建议。

## 安全和 GitHub Copilot 云智能体

由于 Copilot 云智能体会在后台无人监督地执行任务，因此必须设置一些安全限制，确保一切安全：

- Copilot 仅对存储库具有读取权限，对其用于编写代码的分支才具有写入权限。
- 云智能体在 GitHub Actions 中运行，并在单独的临时环境中工作。
- 运行任何 GitHub Actions 工作流前，都需要人工批准。
- 默认情况下，[对外部资源的访问受到限制](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall)，MCP 服务器也包括在内。

## 审查生成的文档

首先，查看 GitHub Copilot 云智能体创建的第一个拉取请求（PR），其中包含为代码添加的文档。你将使用 GitHub.com 上的标准 PR 界面完成审查。

> [!NOTE]
> 查看 PR 时，可能会看到 GitHub Copilot 被防火墙阻止的警告。这是**预期行为**，因为 Copilot 默认只能有限访问外部资源，包括外部 MCP 服务器。如果需要，可以[自定义或禁用 Copilot 云智能体防火墙][agent-firewall]。

1. 返回 github.com 上的存储库。
2. 选择 **Pull Requests**，打开拉取请求列表。
3. 打开标题类似 **Add missing documentation** 或更完整标题的拉取请求。

> [!NOTE]
> 如果 Copilot 仍在处理任务，拉取请求会带有 **[WIP]** 标记。此时请等待 Copilot 完成工作。这可能需要几分钟，可以稍作休息，或回顾目前学到的内容。

4. PR 准备好后，选择 **Files changed** 选项卡并审查更改。

    ![Files changed（已更改的文件）选项卡](../../../_images/shared-pr-files-changed.png)

5. 查看新更新的代码，其中包括新生成的 TSDoc 文档注释和其他文档。具体更改可能会有所不同。

    浏览更改时，留意 TSDoc 文档注释、TypeScript 规范和文件注释头。这些要求来自你在练习 2 开始时查看的自定义指令文件。

6. 审查更新并确认无误后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有等待批准的工作流提示。
8. 如果有工作流等待批准，选择 **Approve and run workflows**。

   ![Approve and run workflows（批准并运行工作流）按钮](../../../_images/shared-approve-workflows.png)
9. 你应该会看到工作流进入拉取请求的检查队列。如果一切顺利，针对这个单体 Astro 应用程序的项目检查就会通过。完成此过程可能需要几分钟。

## 请求 GitHub Copilot 更改

与 Copilot 协作并非单向过程。你可以像提及团队其他成员一样，在拉取请求评论或代码行内评论中提及 Copilot。Copilot 会读取这些评论，并启动新的会话来处理请求。由于结果具有非确定性，我们无法提供固定的请求文本。以下是一些可以要求 Copilot 更新的内容：

- 在每个代码文件开头添加简短的文件注释头，说明文件用途。
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释。
- 添加一份 README，介绍 Astro 应用程序结构。

1. 添加评论来请求 Copilot 修改生成的文档，并像提及其他用户一样提及 **@copilot**。可以使用上面的建议，也可以提出其他文档改进要求。
2. 选择 **View Session**，查看 Copilot 执行更改的过程。注意 Copilot 会启动新会话来更新内容。
3. 选择 **Back to pull request** 即可返回拉取请求。

    ![Back to pull request（返回拉取请求）按钮](../../../_images/ex7-back-to-pr.png)

4. Copilot 完成更改后，拉取请求中会出现新的提交。
5. 选择 **Files changed** 选项卡审查更改。

如果需要，可以继续迭代，直到满意为止。确认满意后，可以将 PR 从草稿转换为准备审查状态，然后合并到 main 分支。

![将 PR 转为准备审查状态](../../../_images/ex7-ready-for-review.png)

## 审查相关游戏功能

接下来，查看 Copilot 为解决“在游戏详情页显示相关游戏”议题创建的 PR。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似 **Show related games on the game details page** 或更完整标题的 PR。
4. 选择 **Files changed** 选项卡，审查生成的代码。
5. 审查更新并确认无误后，返回 **Conversation** 选项卡并向下滚动。
6. 查看是否有等待批准的工作流提示。
7. 如果有工作流等待批准，选择 **Approve and run workflows**。

   ![Approve and run workflows（批准并运行工作流）按钮](../../../_images/shared-approve-workflows.png)
8. 你应该会看到工作流进入拉取请求的检查队列。如果一切顺利，针对这个单体 Astro 应用程序的项目检查就会通过。完成此过程可能需要几分钟。
9. **可选：**你还可以在 codespace 中切换到此分支，手动测试相关游戏功能。前往 codespace，打开终端并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名称，例如 **copilot/fix-8**）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

Copilot 已实现相关游戏功能！和之前一样，你可以与 Copilot 云智能体迭代并请求更新。例如，可以要求 Copilot 调整显示的相关游戏数量，或者确保添加文件注释头和 TSDoc 文档注释（请记住，分配此任务时，你还没有更新自定义指令）。与之前一样，可以在 **Conversation** 选项卡中添加评论来提出请求，Copilot 会读取评论并启动新的会话。

## 审查无障碍功能

最后，审查使用自定义无障碍智能体实现的功能。此 PR 应同时包含练习 3 中要求的高对比度模式，以及练习 4 中通过控制中心提出的浅色模式。

1. 返回 GitHub.com 上的存储库。
2. 选择 **Pull Requests** 选项卡。
3. 选择标题类似 **Add high contrast mode to website** 或更完整标题的 PR。

> [!NOTE]
> 如果 Copilot 仍在处理任务，拉取请求会带有 **[WIP]** 标记。此时请等待 Copilot 完成工作，可能需要几分钟。

4. 选择 **Files changed** 选项卡，审查生成的代码。
5. 审查实现，特别留意以下方面：
   - 用于切换模式的 UI 组件。
   - 用于保存用户偏好的本地存储。
   - 高对比度模式和浅色模式的 CSS 或样式更改。
   - 无障碍属性（ARIA 标签、键盘导航等）。
   - 管理模式切换的 JavaScript/TypeScript 代码。

6. 审查更新并确认无误后，返回 **Conversation** 选项卡并向下滚动。
7. 查看是否有等待批准的工作流提示。
8. 如果有工作流等待批准，选择 **Approve and run workflows**。

   ![Approve and run workflows（批准并运行工作流）按钮](../../../_images/shared-approve-workflows.png)
9. 你应该会看到工作流进入拉取请求的检查队列。如果一切顺利，针对这个单体 Astro 应用程序的项目检查就会通过。完成此过程可能需要几分钟。
10. **可选：**你可以在 codespace 中切换到此分支，手动测试无障碍功能。前往 codespace，打开终端并运行以下命令（将 `<branch-name>` 替换为 Copilot 创建的分支名称）：

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    然后启动应用程序，并在浏览器中测试高对比度和浅色模式切换，确认它们可以正常工作，并能在重新加载页面后保留所选模式。

请注意，自定义无障碍智能体如何帮助 Copilot 根据无障碍最佳实践实现这些功能。如果发现任何无障碍问题或改进点，可以像处理前面的 PR 一样，在评论中提及 **@copilot** 并请求更新。

## 可选练习 — 继续委派工作

当你可以把真实待办事项交给云智能体并转而处理其他工作时，它最能发挥作用。若要培养这种习惯，可以在存储库中创建更多议题并分配给 Copilot。以下是一些建议：

- 在游戏详情页创建支持者兴趣表单。
- 在游戏列表页实现分页。
- 为数据访问辅助函数添加输入验证和错误处理。

## 总结

你已完成云智能体练习。在这些课程中，你：

- **检查了本存储库附带的自定义指令文件**，以便之后查看它们对云智能体输出的影响。
- **将议题分配给 Copilot 云智能体**，并观察它如何设置环境、制定计划和异步执行任务。
- **创建并使用自定义智能体**处理无障碍任务，添加高对比度和浅色模式切换。
- **将 Copilot 智能体页面用作控制中心**，监控并引导无障碍会话。
- **审查并迭代改进云智能体的拉取请求**，通过提及 `@copilot` 请求更改并批准工作流。

## 回顾和后续步骤

你已完成云智能体练习。若想继续探索，其他练习可以补充你在此处学到的内容：

- 🖥️ **[VS Code 练习](../../vscode/)** — 直接在 IDE 中探索 Copilot Chat 智能体模式和 MCP 集成。
- 💻 **[CLI 练习](../../cli/)** — 在终端中交付两项经过审查的更改，体验 Plan 和 Autopilot 模式、智能体技能、自定义 QA 智能体、Playwright MCP、Agent Merge，以及可选的 `/delegate` 云智能体连接方式。

在你自己的存储库中，可以尝试以下后续任务：

- 将重构或测试覆盖率议题分配给云智能体。
- 为其他领域创建自定义智能体。
- 为其他技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 智能体][copilot-agents]
- [将 GitHub 议题分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot 云智能体防火墙][agent-firewall]

---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/

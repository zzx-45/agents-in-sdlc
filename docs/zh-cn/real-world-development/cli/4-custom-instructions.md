---
title: "第 4 课 - 使用自定义指令引导 Copilot"
description: "查看存储库指令，添加文档标准，并将其应用到筛选功能代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

使用生成式 AI 时，上下文至关重要。如果任务需要以特定方式完成，就要确保 Copilot 可以获取相关指导。[指令文件][instruction-files]不仅描述你希望生成什么代码，还能规定代码应如何组织。现在你已经实现了筛选功能，接下来将查看 Copilot 使用的指令、添加一项文档标准，并将其应用到代码中。

本课将学习如何：

- 了解存储库指令和按路径指定的指令文件如何传递给智能体。
- 更新指令文件，确保遵循编码标准。
- 观察指令文件对代码的影响。

## 场景

Tailspin Toys 和优秀的软件开发团队一样，制定了一套开发实践指南和要求，包括：

- 注释应解释意图和不明显的决策，而不是复述代码。
- `db/` 和 `src/lib/` 中导出的函数应使用 TSDoc/JSDoc 说明用途、参数和返回值；如果有可注入的 `db` 参数，也应说明。
- 可重复使用的 Astro 组件应说明其 `Props` 接口；代码变更时应同步更新注释。
- 保留现有格式和 lint 指南。

借助指令文件，你可以确保 Copilot 掌握正确的信息，并按照上述实践完成任务。

## 指令文件

自定义指令可向 Copilot 提供上下文和偏好设置，帮助它了解你的编码风格和要求。借助此功能，你可以引导 Copilot 提供更符合需求的建议和代码片段。你可以为整个存储库创建指令，也可以为特定文件类型创建指令，提供任务级上下文。

指令文件分为两种：

- `.github/copilot-instructions.md` 是一个单独的指令文件，会随存储库的**每个**请求发送给 Copilot。此文件应包含对大多数请求都适用的项目级信息。
- `.github/instructions/*.instructions.md` 文件可为特定语言、文件类型或任务提供指南。

> [!NOTE]
> 其他指令格式及其支持情况会因产品界面而异。依赖特定格式前，请查看[自定义指令支持参考][custom-instructions-support]。

## 查看本项目中的自定义指令文件

项目模板已包含一组指令文件。更改前先查看这些文件，了解其影响。

1. 返回 Codespace。
2. 在 Codespaces 编辑器（不是终端）中打开 `.github/copilot-instructions.md`。
3. 浏览文件，了解其中对项目的简要介绍和编码指南。这些指令适用于你与此存储库中的 Copilot 进行的每次交互。
4. 打开 `.github/instructions` 文件夹并浏览其中的文件。你会看到适用于 Astro 文件、Drizzle 数据层、测试等内容的指令。
5. 打开 `.github/instructions/unit-tests.instructions.md`。查看顶部的 `applyTo` 字段，它指定了一个 glob，用来确定指令适用的文件。
6. 打开 `.github/instructions/drizzle.instructions.md`，查看它指向其他指令文件和项目现有文件的链接。这样可以将较大的指令集拆分成更小、可重复使用的文件，并为 Copilot 提供示例。

## 更新指令文件以符合团队指南

尽管现有文件已是很好的起点，但仍缺少一项标准。接下来会修改核心 `copilot-instructions.md` 文件，确保新生成的 TypeScript 代码包含 TSDoc 注释。

1. 在 `.github/copilot-instructions.md` 中找到 **Code formatting guidance** 部分，通常位于第 35 行附近。
2. 在该部分最后添加以下条目：

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

文件会自动保存！

## 应用更新后的指南

Copilot CLI 会在对话启动时读取存储库指令。保存更新后，退出并恢复筛选会话，让 Copilot 在保留功能上下文的情况下读取新指南。

1. 如果筛选对话仍在运行，输入 `/exit` 退出。Copilot CLI 会自动保存对话。
2. 在存储库根目录的 `game-filters-cli` 分支上恢复已保存的对话：

   ```bash
   copilot --resume
   ```

   如果系统提示，请选择筛选会话，并确认当前检出的是 `game-filters-cli` 分支。
3. 让 Copilot 应用更新后的指南：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff` 并查看已更改的 TypeScript 文件。留意新生成的 TSDoc 注释，并确认这些注释准确说明了代码。

## 总结和后续步骤

你已了解 Copilot CLI 如何获取指令文件中的上下文，并将新的标准应用于功能代码。接下来，[自定义并运行可重复使用的 quality-checks 技能][next-lesson]，确保一致地运行 lint 和测试。

## 资源

- [为 Copilot CLI 添加自定义指令][instruction-files]
- [自定义指令支持][custom-instructions-support]
- [创建有效自定义指令的最佳实践][instructions-best-practices]
- [Awesome Copilot — 指令文件和其他资源合集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/

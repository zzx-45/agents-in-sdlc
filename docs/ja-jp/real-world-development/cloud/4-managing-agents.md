---
title: "演習 4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

ここまでの 2 つの演習では、Copilot cloud agent にユーザー エクスペリエンスの改善や機能の追加に関する 3 つのタスクを依頼しました。cloud agent は非同期かつ自律的に作業しますが、タスクを監視することも重要です。

GitHub.com の[エージェント ページ][agents-page]など、cloud agent に割り当てたタスクを管理するためのツールがいくつかあります。この Mission Control では、オープンなプルリクエスト (PR) があるすべてのエージェント タスクを確認できます。実行された操作を調べたり、進行中のセッションに追加の指示を与えたりできます。

このレッスンでは、次のことを行います。

- エージェント ページを使って cloud agent のタスクを監視します。
- 進行中のセッションに追加機能を依頼します。

## シナリオ

ハイ コントラスト モードを作成するようエージェントに依頼した後、チームはライト モードも追加するよい機会だと考えました。サイトのスタイルを更新し、切り替え機能を追加しているため、ライト モードも含めるのが自然です。エージェントに指示を追加して、ハイ コントラストに加え、ライト モードも実装してもらいましょう。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの状態を確認しましょう。

1. [Copilot agents ページ](https://github.com/copilot/agents)を開きます。
2. メイン ペインと左ペインの両方にあるタスク一覧を確認します。Copilot に割り当てた次のタスクが表示されます。
   - コードベースのドキュメントの更新
   - ゲームを変更する API の生成
   - Web サイトへのハイ コントラスト モードの追加
3. 実行中のタスクを選択し、Copilot が行った操作を確認します。次のような操作があります。
   - リポジトリからのコードのチェックアウト
   - Copilot が作業する環境の作成
   - MCP サーバーのセットアップ
   - 割り当てられたタスクを完了するための各種作業

> [!NOTE]
> 表示される手順は、Copilot の作業状況や進め方によって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインも確認します。PR と変更されたファイルを確認して、追加の監視を行えます。

## cloud agent に指示を追加する

実行中のタスクを確認できました。次は、エージェントがハイ コントラスト モードを作成する際に、ライト モードの切り替えも追加するよう依頼します。

1. ハイ コントラスト モードの追加に関するセッションを選択します。エージェントが付けた名前や作業状況によって、タイトルは異なります。

   ![Mission Control でのアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業を始めたことが示されるまで、数分間セッションを確認します。次の例に似たメッセージが表示されたら、作業が始まっています。
3. **Copilot の作業中にアクティブなセッションに指示を追加**ダイアログに、次のプロンプトを入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![cloud agent タスクの画面で、作業中のアクティブなセッションに指示を追加するダイアログが強調表示されたスクリーンショット](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押して、プロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に取り入れることを確認します。

## Copilot に作業を続けてもらう

前と同じように、Copilot が更新されたタスクに取り組みます。メッセージを送信した時点で作業していた手順が終わると、新しい依頼をワークフローに取り入れます。

今回も完了まで数分かかります。ここまでに学んだことや確認したことを振り返りましょう。

## まとめと次のステップ

このレッスンでは、GitHub Copilot cloud agent のタスクを監視して指示を出すための中心的な場所、Copilot agents ページを確認しました。この Mission Control を使うと、進行中と完了済みのタスクを追跡し、実行中の作業をレビューし、進行中のタスクの範囲を調整したり追加のガイダンスを与えたりできます。

次のことを確認しました。

- Mission Control とエージェント ページを使って、cloud agent のタスクを監視しました。
- 進行中のセッションに追加機能を依頼しました。

Copilot がアクセシビリティ機能を完成させている間に、Copilot が作成したプルリクエストの[反復と改善][next-lesson]に進みます。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタム エージェントについて][custom-agents]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復して改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents

---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプルリクエスト、再利用可能なカスタマイズ、参考資料を振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使って、Tailspin Toys の一連のワークフローに取り組みました。次のことを行いました。

- Codespace を準備し、Copilot CLI をインストールしてプロジェクトを確認し、あらかじめ登録されていたフィルターの issue を見つけました。
- 星評価を追加し、転送したブラウザーで結果を確認して、最初のプルリクエスト (PR) を手動でマージしました。
- フィルターの issue から始め、Plan モードでアプローチを定義し、Autopilot モードで実装し、Interactive モードでレビューしました。
- カスタム命令でエージェントを導き、既存の `quality-checks` スキルをカスタマイズして、ユニット テスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーでフィルターの動作を確認しました。
- 要件、テスト範囲、スキルの結果、ブラウザーの証拠を評価する QA カスタム エージェントを作成して選択しました。
- フィルターの変更全体をレビューし、フィルターの PR で Agent Merge を承認しました。
- コンテキスト、モデル、共有、cloud agent への任意の委任に使うスラッシュ コマンドを確認しました。

## 公開した内容

このワークショップには、それぞれ更新済みの `main` から分岐した、2 つの PR の節目があります。

1. **星評価:** ゲーム カードに、既存の `starRating` と未評価であることを示す状態を表示します。
2. **フィルターと品質ワークフロー:** フィルターを実装し、命令を更新してその機能に適用し、`quality-checks` のレポートをカスタマイズし、QA プロファイルを作成して、関連するテストを追加します。

フィルターの計画から PR の作成まで、同じ会話とブランチで作業しました。ワークショップを簡潔にするため、作業を 1 つの PR にまとめました。

## さまざまな検証方法

自動テスト、自分で行うブラウザー確認、MCP を通じた Copilot のブラウザー操作という、複数の方法でコードを確認しました。`quality-checks` スキルはユニット テスト、lint、型チェックを実行し、新しい形式で結果を報告しました。PR を作成する前に、QA ではそれらの結果に加えて、要件とテスト範囲も確認しました。

追加するテストは、実際の不足を解消するものでなければなりません。QA の実行後に新しいテストが必要ない場合もあります。マージを承認する前にコードと証拠をレビューし、変更後は影響を受ける証拠を更新してください。

## ベスト プラクティス

Copilot に与えるコンテキストとツールが、作業の質を左右します。このワークショップでは、命令を更新し、スキルをカスタマイズし、QA プロファイルを作成し、MCP サーバーを構成しました。これらのカスタマイズは会話をまたいで再利用し、チームのニーズに合わせて調整できます。命令は基準を設定し、スキルは繰り返し行うタスクを記述し、カスタム エージェントは専門の役割を定義し、MCP サーバーは外部ツールに接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合わせて **モードとモデル**を選びます。実装前に方法を検討するときは **Plan**、範囲を絞った変更を対話しながら進めるときは **Interactive**、範囲が明確なタスクには **Autopilot** を使います。定型的な編集には高速なモデルを、複雑な作業にはより高性能なモデルを選びます。

インフラストラクチャと同じくらい、コンテキストも重要です。何を作るのか、なぜ作るのか、どのように作るのかを明確に伝えると、出力が大きく変わります。

## さらに試す

主要なワークフローを学びました。Copilot CLI の便利な機能をいくつか紹介します。

- `/review` を使うと、コード レビュー エージェントに変更を分析してもらえます。
- `/rubber-duck` を使うと、問題について対話し、別の視点を得られます。
- `/fleet` を使うと、独立したサブタスクを並行して調整できます。
- `/worktree` を使うと、別のタスクを分離して作業できます。
- `/delegate` を使うと、Copilot cloud agent にタスクを送信できます。

## 次のステップ

どのツールでも、上達する一番の方法は使い続けることです。実際のコードにも、趣味のコードにも、何年も作ろうと思いながら手を付けられていない小さなアプリにも使ってみましょう。チームと学んだことを共有し、互いの経験から学んでください。そして、ドキュメントも引き続き確認しましょう。

ターミナルから Tailspin Toys を拡張したい場合は、任意の[Foundry Backer Concierge シリーズ][foundry]に進みます。別の環境を試すには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または [Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンド リファレンス][cli-reference]
- [Copilot CLI をカスタマイズする][customize-cli]
- [Copilot CLI でプルリクエストを管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests

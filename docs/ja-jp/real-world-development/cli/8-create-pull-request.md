---
title: "レッスン 8 - 機能のプルリクエストを作成してマージする"
description: "フィルター、命令、スキルの更新、QA プロファイル、テストをまとめてレビューし、プルリクエストを作成して Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルターの実装、命令の更新、スキルの更新、品質保証 (QA) プロファイル、テストが、すべて 1 つのブランチに保存されています。まとめてレビューし、プルリクエストを作成しましょう。星評価のプルリクエスト (PR) は自分でマージしましたが、今回は **Agent Merge** にマージのプロセスを任せます。

> [!NOTE]
> 通常は、機能、命令の更新、スキルの更新、QA エージェントを複数の PR に分けます。ワークショップを簡潔にするため、フィルターと品質ワークフローに関する作業を 1 つの会話とブランチにまとめ、この PR に含めています。

このレッスンでは、次のことを行います。

- Agent Merge とは何か、マージのライフサイクルをどう自動化するかを学びます。
- 機能の変更全体と検証の証拠を確認します。
- フィルターの PR を作成します。
- レビュー後にのみ Agent Merge を有効にし、PR がマージされたことを確認します。

## シナリオ

フィルターのワークフロー全体を通して、Copilot を使って機能を計画、実装、検証してきました。Tailspin Toys では、マージの承認権限を開発者が保持したまま、残りの PR 作業を自動化したいと考えています。

## Agent Merge について

**Agent Merge** は、プルリクエストをマージするために必要な残りの作業を自動化します。有効にすると、Copilot は PR を妨げている問題（失敗した継続的インテグレーション (CI) チェックの修正、レビュー コメントへの対応、必要に応じたリベースなど）に対処し、リポジトリで許可されている場合は GitHub の自動マージを有効にします。

これまでは、自分で **プルリクエストをマージ**を選択していました。Agent Merge にその役割を任せることもできます。Agent Merge を有効にする前に、作業をレビューし、準備ができていることを確認してください。

## Agent Merge で PR を管理する

コードの作成がすべて完了しました。まとめてレビューし、PR を作成して、残りのプロセスを Agent Merge に任せましょう。

1. Codespace に戻ります。
2. `/agent` と入力して、エージェントのダイアログを開きます。
3. オプションの一覧から **Default** を選び、<kbd>Enter</kbd> を選択します。
4. `/pr create` コマンドを使って、新しい PR を作成します。
5. `/pr agentmerge` コマンドを使って、Agent Merge を有効にします。
6. Copilot が PR の継続的インテグレーションの進行状況を監視します。すべて成功すると、マージが実行されます。
7. 「PR #14 was squash-merged successfully.」のような Copilot のメッセージが表示されたことを確認します。

> [!IMPORTANT]
> Agent Merge は、必須の承認、ブランチ保護、マージ キュー、リポジトリ設定、権限不足を回避しません。処理がブロックされた場合は、報告された理由を確認し、リポジトリで許可されていればレビュー済みの PR を手動でマージしてください。

## まとめと次のステップ

コードの生成やテストと検証に加えて、プルリクエストのプロセスも自動化しました。次のことを行いました。

- Agent Merge とは何か、マージのライフサイクルをどう自動化するかを学びました。
- 機能の変更全体と検証の証拠を確認しました。
- フィルターの PR を作成しました。
- レビュー後にのみ Agent Merge を有効にし、PR がマージされたことを確認しました。

続けて、コンテキスト、モデル、共有、任意の cloud agent への委任に使える[便利な Copilot CLI スラッシュ コマンドを確認][next-lesson]します。

## リソース

- [Copilot CLI でプルリクエストを管理する][manage-prs]
- [Copilot CLI コマンド リファレンス][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference

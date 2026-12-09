---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム命令][previous-lesson] |
|:--|

技術的負債に悩んだことがない組織は、ほとんどないでしょう。未解決のセキュリティ問題、更新が必要なレガシー コード、実装する時間がなくバックログに残り続ける機能リクエストなどがあります。GitHub Copilot の cloud agent は、コードの更新や機能の追加などのタスクを自律的に実行できます。作業が完了すると、エージェントは人間の開発者がレビューできるドラフト PR を作成します。面倒な作業を任せて開発を加速し、開発者はより大きな課題に集中できます。

Copilot cloud agent を使って、次のことを確認します。

- コード生成の環境をカスタマイズする方法
- 操作が安全に行われるようにする方法
- issue の範囲を明確に定めることの重要性
- Copilot に issue を割り当てる方法

## シナリオ

Tailspin Toys には、解決したい技術的負債があります。サイトの初期バージョンを作成した委託先が、ドキュメントを適切に整備しませんでした。実際には、ドキュメントがまったくありません。まず、アプリケーションのすべてのエクスポート関数に TSDoc のドキュメント コメントを追加します。

さらに、デザイン チームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリのほかのタイトル、つまり関連ゲームを表示して、ユーザーが引き続きゲームを見て回れるようにします。まだ完成度の高い実装は必要なく、UX の受け入れテストに使える状態を希望しています。この作業は現在ブロッカーですが、優先度の高い別の issue もあります。

どちらも、優先度を下げられてしまうことのあるタスクで、Copilot cloud agent に割り当てるのに適しています。Copilot cloud agent は非同期に作業するので、開発者は別のタスクに集中し、後から戻って作業をレビューし、想定どおりの結果になっているか確認できます。

## GitHub Copilot cloud agent について

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同じように、バックグラウンドでタスクを実行できます。人間の開発者に仕事を依頼するのと同じく、[GitHub issue を Copilot に割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)など、複数の方法で作業を依頼できます。割り当てられると、Copilot は進行状況を追跡するドラフトのプルリクエストを作成し、環境をセットアップして、タスクに取り組みます。作業中でも完了後でも、Copilot のセッションを詳しく確認できます。提案された解決策のレビュー準備ができると、プルリクエストであなたに通知します。

## 範囲を明確にした命令の重要性

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見簡単そうな操作にも、細かく見ると複雑さがあります。[Copilot cloud agent に依頼するタスクの範囲を慎重に決めてください][cloud-agent-best-practices]。AI ペア プログラマーとして扱い、段階を踏んで学び、試し、状況に応じて調整しましょう。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム命令

前の演習では、カスタム命令と、Copilot を導く方法を紹介しました。カスタム命令の演習をすでに行った場合は `.github/copilot-instructions.md` を実際に確認しています。まだの場合は、この機会に簡単に見てみましょう。Copilot cloud agent に作業を依頼する前に、このリポジトリに用意されている命令ファイルを読み取り専用で確認しておくと、後でその影響を見つけやすくなります。

GitHub の Web UI または起動済みの codespace で、次のファイルを開きます。

- `.github/copilot-instructions.md` - **Code standards** セクション、特に TypeScript の規約と TSDoc のドキュメント コメントに関する要件を確認します。
- `.github/instructions/unit-tests.instructions.md` - `applyTo` フロントマターで、命令の対象が `**/*.test.ts` ファイルに限定されていることを確認します。

次のセクションで `Code lacks documentation` issue を cloud agent に割り当てる際は、生成されたプルリクエストに TSDoc のドキュメント コメント、TypeScript の規約、コメント ヘッダーが反映されているか確認してください。後の演習で PR をレビューするときにも、改めて確認します。

## Copilot cloud agent の開発環境を設定する

誰が作業する場合でも、コードの作成には通常、適切な状態を整えるための環境とセットアップ スクリプトが必要です。同様に、Copilot にタスクを割り当てるときも、ソフトウェア エンジニアのように作業するための準備が必要です。

Cloud agent は、作業環境として [GitHub Actions][github-actions] を使います。.github/workflows/copilot-setup-steps.yml ファイルに設定する[専用のセットアップ ワークフロー][setup-workflow]を作成すると、cloud agent が作業を始める前に環境をカスタマイズし、必要な開発ツールや依存関係を用意できます。ラボの流れを整え、この機能を学べるように、事前に設定されています。単一の Astro アプリであるプロジェクトに必要な Node.js、プロジェクトの依存関係、エンドツーエンド テスト用のブラウザー バイナリ、マイグレーションとシードが済んだ SQLite データベースを Copilot が利用できるようにします。

```yaml
name: "Copilot Setup Steps"

# リポジトリの "Actions" タブからセットアップ手順をテストできます
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 必要な権限のうち、手順に必要な最低限を設定します。Copilot は操作用の独自トークンを受け取ります
    permissions:
      # セットアップ手順でリポジトリをクローン (例: 依存関係のインストール) する場合は、`contents: read` 権限が必要です。セットアップ手順でクローンしない場合は、手順の完了後に Copilot が自動的にクローンします
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ - Node.js (アプリ全体が Astro + Drizzle/libSQL になりました)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # ビルドとテストでデータを使えるよう、ローカルの SQLite データベースをマイグレーションしてシードします
      - name: Set up the database
        run: npm run db:setup
```

ほかの GitHub ワークフロー ファイルと似ていますが、重要な点がいくつかあります。

- `copilot-setup-steps` という単一のジョブがあります。このジョブは、Copilot がプルリクエストで作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーがあり、リポジトリの **Actions** タブからワークフローを手動で実行できます。Copilot が実行するまで待たずに、正常に実行されるかテストできます。

## ドキュメントを追加する

ドキュメントが重要なのは誰もが理解していますが、多くのプロジェクトでは情報が古かったり、まったくなかったりします。この種の技術的負債は、対応されないままになることがよくあります。生産性を下げ、コードベースの保守や、新しい開発者の受け入れを難しくします。Copilot はドキュメントの作成を得意としているため、Copilot cloud agent に割り当てるのに適した issue です。バックグラウンドで必要なドキュメントを作成してもらい、後の演習で作業をレビューします。

1. 新しいブラウザー タブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい issue のダイアログを開きます。
4. **Blank issue** を選択して、新しい issue を作成します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. **Create** を選択して、issue を作成します。
8. 右側にある **Assign to Copilot** を選択して、割り当てのダイアログを開きます。

   ![Copilot を issue に割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

   ![Copilot の割り当て詳細](../../../_images/ex4-assign-copilot-details.png)

10. **Pull Requests** タブを選択します。
11. 新しく生成されたプルリクエスト (PR) を開きます。タイトルは `[WIP]: Code lacks documentation` のようなものです。一覧に新しい PR が表示されない場合は、少し待ってからブラウザーを更新します。
12. 数分後、Copilot が作成した TODO リストが表示されます。

> [!NOTE]
> Copilot が作成した TODO リストが PR に表示されるまで、数分かかることがあります。Copilot は環境を用意し (前述のワークフローを実行し)、プロジェクトを分析して、問題に取り組む最善の方法を検討しています。

13. リストと、実行予定のタスクを確認します。
14. プルリクエストのタイムラインを下にスクロールします。Copilot が issue の作業を始めたことを示す更新があります。
15. **セッションを表示**ボタンを選択します。

   ![Copilot のセッション画面](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新されたインジケーターを表示するには、ウィンドウの更新が必要になる場合があります。

16. ライブ セッションをスクロールして、Copilot が問題を解決する様子を確認します。コードを調査して状態を把握し、計画を考えて判断するために一時停止し、コードを作成するまでの流れを確認できます。

完了までには数分かかるでしょう。Copilot cloud agent の主な目的の 1 つは、非同期にタスクを実行し、開発者が別の作業に集中できるようにすることです。この機能を活用するため、もう 1 つのタスクを Copilot cloud agent に割り当ててから、アプリケーションの機能を追加するコードに取り組みます。

## ゲームの詳細ページに関連ゲームのセクションを追加する

GitHub Copilot cloud agent の利点の 1 つは、作業を分けられることです。デザイン チームが希望する関連ゲームのセクションを追加するのに時間がかからないとしても、その時間をほかのタスクに使えます。Copilot cloud agent に作業を依頼しましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい issue のダイアログを開きます。
4. **Blank issue** を選択して、空のテンプレートを使います。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. **Create** を選択して、issue を作成します。
8. 右側にある **Assign to Copilot** を選択して、割り当てのダイアログを開きます。

   ![Copilot を issue に割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

しばらくすると、issue の最初のコメントに 👀 が表示され、Copilot が作業中であることが分かります。

![目の絵文字で issue の作業中であることを示す Copilot](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼に取り組んでいます。Copilot cloud agent はソフトウェア エンジニアのように作業するため、常に監視する必要はありません。完了後にレビューできます。それでは、カスタム エージェントの作成と使用に進みましょう。

## まとめと次のステップ

このレッスンでは、[GitHub Copilot cloud agent][copilot-agents]を確認しました。cloud agent に issue を割り当てると、Copilot が非同期に作業します。技術的負債への対応、新しい機能の作成、あるフレームワークから別のフレームワークへのコード移行などに利用できます。

次のことを確認しました。

- コード生成の環境をカスタマイズする方法
- 操作が安全に行われるようにする方法
- issue の範囲を明確に定めることの重要性
- Copilot に issue を割り当てる方法

cloud agent がバックグラウンドで作業している間に、カスタム エージェントを作成して使うことができます。[Copilot cloud agent は MCP サーバーも利用でき][cloud-agent-mcp]、カスタム命令にも対応しています。カスタム命令については、前のモジュールで確認しました。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップ ワークフローに関するベスト プラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタム エージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions

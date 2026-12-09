---
title: "演習 2 - Copilot agent mode で機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションの最も簡単な更新でも、通常は複数のファイルを変更し、テストを実行するなどの作業が必要です。開発者は、必要なファイルを探し、変更を加え、テストを実行し、デバッグし、更新し忘れたファイルを見つけ、さらに変更を加えるという流れで作業します。こうした作業が繰り返されます。

このようなときに、Copilot agent mode が役立ちます。

Copilot agent mode は、IDE 内でより自律的に作業するように設計されています。開発者と同じように、既存のプロジェクト構成を調べ、必要な変更を行い、テストなどのタスクを実行して、見つかった問題を自動的に修正します。agent mode を使って、サイトに新しい機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、agent mode と cloud agent は異なる用途を想定しています。Agent mode は IDE 内で作業するため、すばやいフィードバックを得て対話しながら進められます。Cloud agent はチームの一員のように非同期で作業するペア プログラマーとして設計されており、issue やプルリクエストを通じてやりとりします。

この演習では、次のことを学びます。

- Copilot agent mode がプロジェクトを調べ、関係するファイルを特定し、複数のファイルにわたって連携した変更を行う方法
- GitHub Copilot agent mode が UI とデータレイヤーに新しい機能を実装する方法
- コードベースにマージする前に、Copilot agent mode が生成した変更とテストをレビューする方法

## シナリオ

ゲームの一覧が増えてきたため、カテゴリと発行元で絞り込めるようにします。前の演習ですでに発行元のヘルパーを追加しました。次は、Copilot agent mode を使って、残りのデータレイヤー、UI、テストを完成させます。

## Tailspin Toys の Web サイトを実行する

変更を加える前に、現在の機能を把握するため Tailspin Toys の Web サイトを確認しましょう。

この Web サイトは、開発者をテーマにしたボードゲームのクラウドファンディング プラットフォームです。ゲームの一覧と詳細を表示できます。単一の Astro アプリで、ビルド時にページを静的 HTML として生成します。ページは Drizzle ORM を使って、フロントマターからローカルの SQLite データベースを直接クエリします。別のバックエンド API やクライアント側の UI フレームワークはありません。再利用可能なデータアクセス ヘルパーは `src/lib/` にあり、操作性は標準の DOM API を使う小さなスコープ付き Astro `<script>` で追加します。

### Web サイトを起動する

Web サイトを簡単に実行できるように、単一の Astro 開発サーバーを起動する `npm run dev` タスクが用意されています。次の手順で GitHub Codespace から実行できます。

1. codespace に戻ります。前の演習の後であれば、`main` に戻っているはずです。
2. Codespace 内で <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. フィルター作業用のブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドを実行して、Web サイトを起動します。

   ```bash
   npm run dev
   ```

   Astro の開発サーバーが起動すると、次のような URL のバナーが表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321` のブラウザー ウィンドウを開くダイアログが表示された場合は、**x** を選択して閉じます。

5. ターミナルに表示された Astro サーバーのアドレス `http://localhost:4321` を、<kbd>Command</kbd> (Mac) または <kbd>Ctrl</kbd> (Windows/Linux) を押しながら選択して、Web サイトを開きます。

> [!NOTE]
> codespace で localhost の URL を選択すると、`https://<your-codespace-name>-4321.app.github.dev/` に自動的に転送されます。これは、Web サーバーをホストしている codespace へのプライベート トンネルです。

### Web サイトを確認する

Web サイトが起動したら、機能を確認します。主な機能は次のとおりです。

- **ホーム ページ:** タイトル、画像、説明とともにボードゲームの一覧を表示します。
- **ゲーム詳細ページ:** ゲームを選択すると、タイトル、説明、発行元、カテゴリなどの詳しい情報が表示されます。

## Copilot でバックログを確認する

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めてください。モードとモデルの選択は演習によって異なります。必要な場合は、各手順で説明します。

Web サイトの初期実装は動作しますが、新しい機能を追加して改善したいと考えています。まずバックログを確認しましょう。テンプレートからプロジェクトをセットアップすると、issue のバックログが自動的に作成されています。GitHub Copilot に内容を表示してもらいます。

1. Chat ビューのエージェントの一覧で **Agent** を選択します。**Agent** エージェントは、複数のファイルにわたる変更を自律的に計画して実装し、ターミナル コマンドを実行して、ツールを呼び出します。

   ![Chat ビューのエージェント選択を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデルの一覧から **Claude Sonnet 4.5** を選択します。

> [!CAUTION]
> このワークショップの作成者が、特定のモデルを推奨しているわけではありません。ワークショップの作成時に Claude Sonnet 4.5 を使ったため、手順にも記載しています。受け取るコードの提案に一貫性を持たせ、快適に学べることを期待しています。ただし、LLM の動作は確率的なので、ワークショップに記載された内容と異なる提案が出ることがあります。これは正常な動作です。

> [!NOTE]
> LLM の動作は確率的なため、Copilot が異なる MCP コマンドを使うことがありますが、タスクは実行できるはずです。

3. 次のプロンプトを送信し、バックログにある issue を Copilot に確認してもらいます。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue** を選択して、すべての issue を一覧表示するコマンドを実行します。
5. 生成された issue の一覧を確認します。

Copilot がユーザーに最も役立つと思われる項目に基づいて、優先順位も付けてくれます。

## 命令ファイルを確認する

エージェントにコードを生成してもらう前に、Copilot にコンテキストを提供する命令ファイルを確認しましょう。Web サイトに機能を追加する方法を説明する [user interface (UI)][ui-instructions] ファイルを使います。

1. codespace で `.github/instructions/ui.instructions.md` を開きます。
2. 機能追加に関する全般的なガイダンスを確認します。次の内容が含まれています。
   - アーキテクチャの概要
   - コンポーネントの設計、テスト容易性、アクセシビリティの原則
   - 次のようなファイルの種類別の命令ファイルへのリンク
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> 命令ファイルから、ほかの命令ファイルやプロジェクト内のファイルを参照できます。パスは命令ファイルの場所からの相対パスです。命令を再利用し、複雑な内容を管理しやすい単位に分け、例やテンプレートを示せます。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md

## フィルター機能を実装する

フィルター機能を完成させるには、少なくとも次の 3 か所を更新します。

- データレイヤー (`src/lib/`) の残りのフィルター ロジックを追加または調整します。
- フィルターの動作を確認するテストを追加または更新します。
- ゲーム一覧ページを更新し、フィルター UI を追加します。

さらに、すべてのテストを実行して成功したことを確認してから、コードベースにマージする必要があります。Copilot agent mode にこれらの作業を任せましょう。

1. Copilot との現在の会話を続けるか、**New Chat** を選択して新しい会話を始めます。
2. **Add Context**、**Instructions**、**ui** の順に選択し、命令ファイルを追加します。

   ![UI 命令ファイルを選択する例を示すスクリーンショット](../../../_images/ex3-select-instructions-file.png)

3. Chat ビューのエージェントの一覧で **Agent** が選択されていることを確認します。

   ![Chat ビューのエージェント選択を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. モデルが **Claude Sonnet 4.5** のままであることを確認します。
5. バックログにある関係する issue の要件に基づいて機能を実装するよう、次のプロンプトで Copilot に依頼します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot がプロジェクトを調べ、機能に関係するファイルを見つける様子を確認します。データレイヤーのヘルパー、UI、テストの両方を見つけた後、ファイルを変更してテストを実行します。

   ![Copilot がプロジェクト ファイルを調べている様子を示すスクリーンショット](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot はプロジェクトを調べ、ファイルを変更し、テストを実行するなど、複数の作業を行います。タスクやコードベースの複雑さによっては、数分かかることがあります。作業中、コード エディターに **Keep** と **Undo** のボタンが表示されることがあります。Copilot が完了すると、すべての変更に対して **Keep** または **Undo** を選択できるようになるため、作業中に選択する必要はありません。

7. Copilot に求められたら、**Continue** を選択してテストを実行します。

   ![テストを実行してよいか Copilot Chat パネルが確認するダイアログのスクリーンショット](../../../_images/ex3-agent-mode-run-tests.png)

8. 作業中に一時停止したり、テストが失敗したりすることがあります。問題ありません。Copilot は、タスクを完了してエラーがないと判断するまで、コード生成とテストを繰り返します。

   ![Copilot Agent Mode のチャット セッションが完了した状態を示すスクリーンショット](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに問題がないか確認します。

> [!CAUTION]
> Copilot や AI ツールが生成したコードは、必ずレビューしてください。

10. Web サイトを開いたブラウザーに戻り、新しい機能を試します。
11. すべてが動作することを確認し、コードのレビューが終わったら、Copilot Chat ウィンドウで **Keep** を選択します。

## まとめと次のステップ

おめでとうございます。この演習では、GitHub Copilot agent mode を使って Tailspin Toys の Web サイトに機能を追加する方法を確認しました。次のことを学びました。

- GitHub Copilot agent mode が UI とデータレイヤーに新しい機能を実装する方法
- Copilot agent mode がプロジェクトを調べ、関係するファイルを特定し、複数のファイルにわたって連携した変更を行う方法
- コードベースにマージする前に、Copilot agent mode が生成した変更とテストをレビューする方法

次は、[Playwright MCP サーバーで機能をテストし][next-lesson]、プルリクエストを作成します。

### ボーナス演習 - ページネーションを実装する

ゲームの一覧が増えるにつれて、ページネーションが必要になります。この演習で学んだことを使い、Copilot にページネーションを追加するよう依頼します。次の点を検討してください。

- 既存の命令ファイルを使うなど、既存のベスト プラクティスに従います。
- ページサイズをユーザーが選べるようにするか、固定にするかなど、ページネーションの方法を検討します。
- 希望どおりの実装にするため、必要なガイダンスを Copilot に伝えるプロンプトを作成します。
- GitHub Copilot に変更やコンテキストを追加で伝えながら、何度か調整する必要があるかもしれません。Copilot を使う際によくある進め方です。

## リソース

- [Copilot の ask、edit、agent mode: それぞれの役割と使い分け][choose-mode]
- [VS Code の agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode

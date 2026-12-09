---
title: "演習 1 - カスタム命令 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Agent mode →][next-lesson]

生成 AI を使う際は、コンテキストが重要です。タスクを特定の方法で実行したい場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを参照できるようにします。特定のコンテキストを Copilot に伝える方法はいくつかあります。その中でも重要なのが、コード生成のガイダンスを提供する[命令ファイル][instruction-files]です。

この演習では、次のことを行います。

- リポジトリのカスタム命令と、パスを対象にした命令ファイルを通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメントの標準が Copilot に伝わる方法を確認します。
- 現在の命令のまま、フィルター機能の最初のデータ部分 (発行元ヘルパー) を生成します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する新しい標準を追加します。
- 同じプロンプトを再実行し、生成されたコードに新しい標準が反映されることを確認します。
- 命令の更新とフィルター機能の一部を `main` にコミットし、次の演習で Copilot が最新のガイダンスを利用できるようにします。

> [!CAUTION]
> 生成されたコードが、指定した標準の一部に従わないことがあります。Copilot の動作は確率的です。この演習では、命令を更新した後の傾向の変化を確認します。生成結果を文字単位で一致させることが目的ではありません。

## 命令ファイル

### シナリオ

Tailspin Toys には、開発プラクティスに関するガイドラインと要件があります。たとえば、次のとおりです。

- データレイヤーには、必ずユニット テストを用意します。
- UI はダーク モードにし、現代的な見た目にします。
- TSDoc のドキュメント コメントをコードに追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメント ブロックを追加します。

命令ファイルを使うと、Copilot に適切な情報を提供し、これらのプラクティスに沿ってタスクを実行できます。

### カスタム命令

カスタム命令を使うと、コンテキストや好みを Copilot に伝え、コーディング スタイルや要件を理解しやすくできます。適切な提案やコード スニペットを得るために役立ちます。好みのコーディング規約、ライブラリ、コードに含めたいコメントの種類などを指定できます。リポジトリ全体、または特定のタスクやファイルの種類を対象に命令を作成できます。

命令ファイルには、次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべての**リクエストで Copilot に送信される単一の命令ファイルです。多くの Copilot Chat または CLI リクエストに関係する、技術スタック、開発中の内容、ベスト プラクティス、全般的なガイダンスなどのプロジェクト レベルの情報を記載します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイルの種類を対象に作成できます。TypeScript や Astro などの特定の言語や、UI コンポーネントの作成、ユニット テストの追加などのタスクに関するガイドラインを記載できます。

> [!NOTE]
> IDE で作業する場合、命令ファイルは Copilot Chat によるコード生成でのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリ レベルの命令と、`applyTo` フロントマターを持つ `*.instructions.md` ファイルの両方を使います。
>
> また、Copilot は AGENTS.md や CLAUDE.md など、[ほかの規格に基づく命令ファイル][custom-instructions-support]もサポートしています。

### 命令ファイルを管理するためのベスト プラクティス

命令ファイルの作成方法を詳しく説明することは、このワークショップの範囲外です。ただし、サンプル プロジェクトには代表的な方法が含まれています。基本的には、次のようにします。

- `copilot-instructions.md` には、開発中の内容、プロジェクトの構造、全般的なコーディング標準など、プロジェクト レベルのガイダンスを記載します。
- `*.instructions.md` ファイルには、特定のファイルの種類 (ユニット テスト、Astro コンポーネント、データレイヤー) や特定のタスクに関する命令を記載します。
- 自然な言葉を使い、明確なガイダンスと、コードのよい例や避けるべき例を示します。

命令ファイルの作成方法に決まった形はありません。AI の使い方に唯一の正解がないのと同じです。実際に試しながら、プロジェクトに合った方法を見つけましょう。

> [!TIP]
> GitHub Copilot を使うすべてのプロジェクトで、しっかりした命令ファイルを用意することをお勧めします。このプロジェクトのファイルを調べると、[UI の更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク用の命令が見つかります。
>
> Copilot に命令ファイルを作成してもらうこともできます。操作方法は利用する環境によって異なります (たとえば VS Code の **チャットを構成 → エージェントの命令を生成**、Copilot CLI の `/init`)。それぞれの環境に関するレッスンで、関係する箇所を紹介します。
>
> テンプレートや出発点を探していますか。[awesome-copilot][awesome-copilot] では、命令ファイル、カスタム エージェント、その他のリソースを見つけられます。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム命令ファイルを確認する

このリポジトリに用意されている命令ファイルを読んでみましょう。中核となる `copilot-instructions.md` が 1 つと、さまざまなタスク向けの `*.instructions.md` ファイルがあります。エディターまたは GitHub の Web UI で開きます。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡単な説明と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下には、**GitHub Actions Workflows** のガイダンスもあります。これらの命令は、Copilot とのあらゆるやりとりに適用されます。
3. `.github/instructions` フォルダーを開いて内容を確認します。Astro ファイル、Drizzle データレイヤー、テストなどの命令があります。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭にある `applyTo` フィールドを確認します。このフィールドは、リポジトリのルートからの相対パスで対象ファイルを決める glob を指定します。ここでは、`**/*.test.ts` に一致するファイルなど、TypeScript のテスト ファイルが対象になります。
5. このプロジェクトでユニット テストを作成するための命令を確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` を開いて末尾までスクロールします。ほかの命令ファイル (`unit-tests.instructions.md` など) や既存のプロジェクト ファイルへのリンクがあります。大きな命令セットを再利用可能な小さなファイルに分け、コード生成時に Copilot が参考にできる例を示せます。ここにあるパスは、リポジトリのルートではなく命令ファイルを基準とした相対パスです。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションではプロジェクトのコーディング標準を説明していますが、コード内のドキュメントに関する要件はまだありません。次の手順では、TSDoc のドキュメント コメントとファイル コメント ヘッダーのルールを追加します。

## 変更用ブランチを作成する

ベスト プラクティスに沿って、変更用のブランチを作成します。

1. 前の演習で使った codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 命令を更新する前に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めてください。モードとモデルの選択は演習によって異なります。必要な場合は、各手順で説明します。

カスタム命令の影響を確認するため、まず現在の命令ファイルのままプロンプトを送信します。後で命令ファイルを更新し、同じプロンプトをもう一度送信して違いを確認します。

1. 前の演習のエディター タブが開いている場合は閉じ、Copilot に必要なコンテキストだけが渡されるようにします。
2. Copilot がヘルパーの配置場所を把握できるように、`src/lib/publishers.ts` を開きます。
3. Chat ビューのエージェントの一覧で **Agent** を選択し、Copilot がファイルを変更できるようにします。

   ![Chat ビューのエージェント選択を示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot がプロジェクトを調べて、コードを変更します。多くの場合、ヘルパーのファイルとテストが変更されます。
6. 提案されたヘルパーは、型付きの関数であることを確認します。最初の引数に `db` クライアントを受け取り、型付きの配列で発行元を返します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータレイヤー規約に基づいています。
7. 提案されたコードには、TSDoc のドキュメント コメントとファイル レベルのコメント ヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot の動作は確率的なため、指示がなくてもドキュメント コメントを追加する可能性があります。その場合も問題ありません。命令を更新した後に動作がより一貫することが、この演習の目的です。

## リポジトリ全体に適用する標準を追加する

前述のとおり、`.github/copilot-instructions.md` はプロジェクト レベルの情報を Copilot に提供します。コードの提案を改善するため、リポジトリのコーディング標準を記載しましょう。

1. `.github/copilot-instructions.md` を開き直します。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。ここではプロジェクトのコーディング標準が説明されていますが、コード内のドキュメントに関するルールがありません。そのため、生成されたヘルパーにはドキュメント コメントがありませんでした。
3. 既存の標準の直後に、ファイル コメント ヘッダーと TSDoc のドキュメント コメントを Copilot に追加させる次の行を挿入します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、命令ファイルは、全般的なガイダンスを記載するリポジトリ レベルのファイル (`.github/copilot-instructions.md`) にも、特定の言語、ファイルの種類、タスクを対象にする `*.instructions.md` ファイルにも作成できます。今回追加したドキュメント コメントのルールのように、プロジェクト全体に適用する標準は、リポジトリ レベルのファイルに記載するのが適切です。

## プロンプトを再実行して変化を確認する

1. Copilot Chat に戻り、**New Chat** を選択して会話を新しくします。
2. Copilot が適切なファイルに注目できるよう、`src/lib/publishers.ts` をもう一度選択します。
3. 前と**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルの先頭に、次のようなコメント ブロックが追加されていることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 関数に次のような TSDoc コメントが追加されていることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

Copilot に新しいプロジェクト標準に従うよう指示し、次の演習で使用するコードに適用しました。

## 命令をコミットしてブランチをプッシュする

命令ファイルもリポジトリ内のほかのファイルと同じように、ソース管理で管理します。命令とブランチをコミットしてプッシュしましょう。

1. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
2. ターミナルで次のコマンドを実行し、命令とヘルパーの変更があることを確認します。

   ```bash
   git status
   ```

3. ターミナルで、命令の更新と Copilot がヘルパーの基盤として変更したファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status にほかの関連ファイル (例: テスト) が表示される場合は、それらも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ターミナルで、ブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチをプッシュしたら、バックログにあるドキュメント標準の issue に関連付けてプルリクエストを作成します。手動で行うこともできますが、プロジェクトに接続済みの GitHub ツールを Copilot に使ってもらえます。issue を見つけ、issue をクローズする PR を作成してから、マージするよう依頼します。

> [!NOTE]
> この演習では、初めて Copilot に GitHub 上の操作を依頼します。プロジェクトのテンプレートでは、GitHub のツールがワークスペースにあらかじめ接続されています。セットアップは不要です。Copilot がツールを初めて使うときに、VS Code で GitHub へのサインインを求められることがあります。画面の案内に従って認証します。この接続のしくみ (Model Context Protocol) については、後の演習で説明します。

1. codespace で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、エージェントの一覧で **Agent** が選択されていることを確認します。
3. 命令ファイルの更新に関する issue を見つけ、現在のブランチから PR を作成するよう Copilot に依頼します。PR には命令の更新と新しい発行元ヘルパーの基盤の両方を記載します。

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が issue を探して PR を作成します。
5. GitHub の操作を代わりに実行する許可を **Allow** で求められたら、コマンドを確認してから必要に応じて選択します。
6. PR が作成されたら、次のプロンプトを使って PR をマージし、ブランチを `main` に戻すよう Copilot に依頼します。

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. GitHub の操作やシェル コマンドを代わりに実行する許可を求められたら、コマンドを確認してから必要に応じて **Allow** を選択します。

GitHub Copilot の助けを借りて、プルリクエストを作成してマージできました。

## まとめと次のステップ

このプロジェクトで Copilot が命令ファイルからコンテキストを取得する方法を確認し、Copilot Chat を使って次のことを行いました。

- 現在の命令を使ってコード生成のプロンプトを送信し、Copilot の生成結果を確認しました。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する新しい標準を追加しました。
- 同じプロンプトを再実行し、生成されたコードに新しい標準が反映されることを確認しました。
- 命令の更新とヘルパーの基盤を `main` にコミットし、次の演習で使えるようにしました。

次は、Copilot がコードベース全体に新しい機能を追加する際に、[agent mode で命令を適用][next-lesson]します。

## リソース

- [GitHub Copilot のカスタマイズに使う命令ファイル][instruction-files]
- [効果的なカスタム命令を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot のカスタム命令を改善する 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム命令][personal-instructions]
- [Awesome Copilot — 命令ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/

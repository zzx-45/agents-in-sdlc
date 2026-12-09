---
title: "演習 1 - カスタム命令 (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使う際は、コンテキストが重要です。タスクを特定の方法で実行したい場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを参照できるようにします。[命令ファイル][instruction-files]を使ってガイダンスを提供すると、Copilot は実行する内容だけでなく、その方法も理解できます。

この演習では、次のことを行います。

- リポジトリのカスタム命令と、パスを対象にした命令ファイルを通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメントの標準が Copilot に伝わる方法を確認します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する新しい標準を追加します。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、この演習では変更前と変更後のプロンプトを比較しません。Copilot cloud agent は GitHub issue を使って非同期に作業するため、リアルタイムで並べて効果を示すのは困難です。cloud agent が作成したプルリクエストをレビューする際に、このハーネスの後半で命令ファイルの影響を確認します。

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

## リポジトリ全体に適用する標準を追加する

この演習で編集するのは、次の 1 か所だけです。ドキュメントを TSDoc のコメントとファイル レベルのコメント ヘッダーとしてコードに記載する、プロジェクト全体のルールを追加します。後で issue を割り当てると、cloud agent はこのルールに従います。

編集する前に、作業用ブランチを用意します (cloud agent は issue の対象ブランチにある命令を読み込みますが、変更をきちんとコミットするため、ここではブランチを使います)。

1. codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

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

## 命令の更新をコミット、プッシュ、マージする

Cloud agent は、issue の対象ブランチにある命令ファイルを読み込みます。次の演習で Copilot に issue を割り当てると、Copilot は `main` からブランチを作成します。cloud agent が命令を読み込めるように、変更を `main` にマージする必要があります。

1. 変更をステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` に向けたプルリクエストを作成し、マージします。次の演習で issue を割り当てると、cloud agent がこの命令に従います。

> [!TIP]
> このワークショップで `main` を直接使う場合は、ブランチの作成を省略して `main` に直接コミットできます。ここでは、実際のプロジェクトで行う方法に沿ってブランチを使います。

## まとめと次のステップ

このプロジェクトで Copilot が命令ファイルからコンテキストを取得する方法を確認し、`.github/copilot-instructions.md` にリポジトリ全体に適用する新しい標準を追加しました。このハーネスの残りの演習で、cloud agent が生成するプルリクエストにその標準が反映されます。

次は、Copilot cloud agent に[最初の issue を割り当てます][next-lesson]。

## リソース

- [GitHub Copilot のカスタマイズに使う命令ファイル][instruction-files]
- [効果的なカスタム命令を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot のカスタム命令を改善する 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — 命令ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/

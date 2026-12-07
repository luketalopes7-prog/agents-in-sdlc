---
title: "演習 1 - カスタム instruction (Cloud agent)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進める必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを利用できるようにしましょう。[instruction file][instruction-files] を使うと、Copilot に必要なことだけでなく、その進め方も伝えられます。

この演習では、次のことを行います。

- リポジトリのカスタム instruction とパス単位の instruction file を通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot にどう伝わるかを確認します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加します。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、この演習では更新前と更新後のプロンプトを比較しません。Copilot cloud agent は GitHub issue を非同期で処理するため、instruction の影響をリアルタイムで並べて示すのは困難です。cloud agent が作成するプルリクエストをレビューする際に、その影響を確認します。

## Instruction file

### シナリオ

優れた開発チームである Tailspin Toys には、開発プラクティスに関するガイドラインと要件があります。たとえば、次のとおりです。

- データ レイヤーには必ずユニット テストを用意します。
- UI はダーク モードにし、現代的な印象にします。
- コード内のドキュメントには TSDoc doc comment を使います。
- 各ファイルの先頭に、ファイルの役割を説明するコメント ブロックを追加します。

instruction file を使い、これらのプラクティスに沿ってタスクを実行できるように Copilot に必要な情報を提供します。

### カスタム instruction

カスタム instruction を使うと、コンテキストや設定を Copilot に伝え、コーディング スタイルや要件を理解したうえでコードを提案できるようになります。コーディング規約、ライブラリ、コメントの書き方などを指定できます。リポジトリ全体に適用する instruction と、特定のファイル種別を対象にした instruction を作成できます。

instruction file には 2 種類あります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべて**のリクエストで Copilot に送られる単一の instruction file です。Copilot へのほとんどの chat や CLI リクエストに関係する、プロジェクト レベルの情報を含めます。技術スタック、作成中のものの概要、ベスト プラクティス、その他の全体的なガイダンスなどです。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイル種別を対象に作成できます。TypeScript や Astro などの言語、UI コンポーネントの作成、ユニット テストの追加などのタスクに関するガイドラインを提供できます。

> [!NOTE]
> IDE で作業する場合、instruction file は Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリ レベルの instruction と、`applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方を使います。
>
> また Copilot は、AGENTS.md や CLAUDE.md など、[他の標準に基づく instruction file][custom-instructions-support]もサポートしています。

### Instruction file を管理するためのベスト プラクティス

instruction file の作成に関する詳しい説明は、このワークショップの範囲外です。ただし、サンプル プロジェクトの例は代表的な方法を示しています。概要は次のとおりです。

- `copilot-instructions.md` には、作成中のものの説明、プロジェクト構造、全体的なコーディング標準など、プロジェクト レベルのガイダンスを記述します。
- `*.instructions.md` ファイルは、ファイル種別 (ユニット テスト、Astro コンポーネント、データ レイヤー) や特定のタスクに関する具体的な instruction に使います。
- 自然な言葉で明確にガイダンスを書きます。コードの良い例と、避けるべき例を示します。

instruction file の作成方法も AI の活用方法も、唯一の正解はありません。プロジェクトに合う方法を試しながら見つけてください。

> [!TIP]
> GitHub Copilot を使うすべてのプロジェクトには、十分な instruction file を用意してください。このプロジェクトには、[UI 更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けのファイルがあります。
>
> Copilot に instruction file を作成してもらうこともできます。各環境での方法は異なります (たとえば VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init`)。このワークショップでは、関連する箇所で各環境の方法を説明します。
>
> テンプレートや出発点を探していますか。[awesome-copilot][awesome-copilot] には instruction file、カスタム エージェント、その他のリソースが集められています。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム instruction file を確認する

このリポジトリに用意されている instruction file を読みましょう。中核となる `copilot-instructions.md` が 1 つあり、さまざまなタスク向けに `*.instructions.md` ファイルが複数あります。エディターまたは GitHub Web UI で開いてください。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡潔な説明と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下には、**GitHub Actions Workflows** に関するガイダンスもあります。これらは Copilot とのすべてのやり取りに適用されます。
3. `.github/instructions` フォルダーを開いて内容を確認します。Astro ファイル、Drizzle データ レイヤー、テストなどに関する instruction があります。
4. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドには、instruction の適用対象を決める glob が設定されています。この例では、`**/*.test.ts` に一致する TypeScript テスト ファイルが対象です。
5. このプロジェクトのユニット テスト作成に関する instruction を確認します。
6. 最後に `.github/instructions/drizzle.instructions.md` を開き、末尾までスクロールします。`unit-tests.instructions.md` などの他の instruction file や、プロジェクト内の既存ファイルへのリンクがあります。大きな instruction を小さな再利用可能なファイルに分け、Copilot がコード生成時に参照できる例を示せます。(ここにあるパスはリポジトリのルートではなく、instruction file からの相対パスです。)

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング標準が記載されていますが、コード内のドキュメント化はまだ必須ではありません。次の手順で、TSDoc doc comment とファイル コメント ヘッダーのルールを追加します。

## リポジトリ全体に適用する標準を追加する

次は、この演習で行う唯一の編集として、コード内のドキュメントに TSDoc doc comment とファイル レベルのコメント ヘッダーを使うプロジェクト全体のルールを追加します。後の演習で issue を割り当てると、cloud agent がこのルールを読み取ります。

編集の前に、変更用のブランチを作成します (cloud agent は issue が対象とするブランチの instruction を読み取りますが、変更をきれいにコミットするためにブランチを使います)。

1. Codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前に説明したように、`.github/copilot-instructions.md` は Copilot にプロジェクト レベルの情報を提供します。コードの提案を改善するために、リポジトリのコーディング標準を記述しましょう。

1. `.github/copilot-instructions.md` をもう一度開きます。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。プロジェクトのコーディング標準は記載されていますが、コード内のドキュメント化に関するルールがありません。そのため、生成された helper に doc comment がありませんでした。
3. 既存の標準のすぐ下に次の Markdown 行を追加し、ファイル コメント ヘッダーと TSDoc doc comment を追加するよう Copilot に指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、instruction file は全体的なガイダンス向けのリポジトリ レベル (`.github/copilot-instructions.md`) にも、特定の言語、ファイル種別、タスク向けの `*.instructions.md` にも作成できます。今回追加した doc comment のルールのように、プロジェクト全体に適用する標準にはリポジトリ レベルのファイルが適しています。

## instruction の更新をコミット、プッシュ、マージする

Cloud agent は、issue が対象とするブランチから instruction file を読み取ります。次の演習で Copilot に issue を割り当てると、`main` からブランチを作成します。そのため、cloud agent が instruction の変更を読み取れるよう、`main` にマージする必要があります。

1. 変更を stage してコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプルリクエストを開き、マージします。次の演習で issue を割り当てる際、cloud agent はこれらの instruction を読み取ります。

> [!TIP]
> このワークショップでは、`main` に直接作業してもかまいません。その場合はブランチを作成せず、`main` に直接コミットできます。ブランチを使う手順は、実際のプロジェクトでの作業方法を再現しています。

## まとめと次のステップ

このプロジェクトで Copilot が instruction file からコンテキストを取得する方法を確認し、`.github/copilot-instructions.md` にリポジトリ全体に適用する標準を追加しました。残りのハーネスで cloud agent が作成するプルリクエストをレビューする際に、この標準が反映されていることを確認します。

次は、[初めての issue を Copilot cloud agent に割り当て][next-lesson]ます。

## リソース

- [GitHub Copilot のカスタマイズ用 instruction file][instruction-files]
- [効果的なカスタム instruction を作成するためのベスト プラクティス][instructions-best-practices]
- [Copilot に適したカスタム instruction を書くための 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/

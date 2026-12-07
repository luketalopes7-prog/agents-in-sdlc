---
title: "演習 4 - カスタム エージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタム エージェントとは

GitHub Copilot の[カスタム エージェント][custom-agents-concept]を使うと、開発ワークフローにある特定のタスクや分野に合わせて、専用の AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダーに Markdown ファイルを作成し、目的を絞った instruction、ベスト プラクティス、コーディング パターン、分野固有の知識を指定します。チームの専門知識を再利用可能なエージェントにまとめることができます。たとえば、[WCAG][wcag] 準拠を徹底するアクセシビリティ エージェント、セキュア コーディングに従うセキュリティ エージェント、一貫したテスト パターンを維持するテスト エージェントなどです。

カスタム エージェントは、プロジェクト内の `.github/agents` フォルダーにある Markdown ファイル、またはグローバルな `~/.copilot/agents` にあるファイルで定義します。各ファイルには少なくとも `name` と `description` を含む YAML frontmatter を記述し、その後にエージェントの動作、専門知識、instruction を定義する Markdown プロンプトを続けます。

### カスタム エージェントと agent skill の違い

カスタム エージェントと [agent skill][agent-skills-concept] には一部共通点があります。どちらも主に Markdown ファイルで定義し、AI が作業を行う方法を説明します。簡単に分けると、**カスタム エージェントは作業者、skill はツール**です。

カスタム エージェントは独自のコンテキスト ウィンドウを持ち、skill や他のエージェントを調整しながら作業します。このラボでは、アクセシビリティ用のカスタム エージェントがアクセシビリティ ガイドラインに沿ってサイトをレビューし、更新します。その作業の一環として、プルリクエスト ワークフロー用 skill やテストを実行・管理する skill などを呼び出すことができます。

> [!NOTE]
> カスタム エージェントの作成に唯一の正解はありません。AI の他の活用方法と同様に、環境やシナリオに合わせて試し、改善してください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toys は、視覚能力や好みにかかわらず、すべての利用者がクラウドファンディング プラットフォームを使えるように取り組んでいます。利用者から、現在のダーク テーマは文字と背景のコントラストが不十分で読みづらいという意見が寄せられました。このアクセシビリティの課題に対処するため、デザイン チームは利用者が切り替えられるハイ コントラスト モードの実装を依頼しました。

アクセシビリティは重要なので、できるだけ早く実装したいと考えています。カスタム エージェントを使って機能を生成します。

この演習では、次のことを行います。

- 既存のアクセシビリティ用カスタム エージェントをレビューします。
- Copilot Chat でアクセシビリティ エージェントを使い、ハイ コントラスト モードを実装します。

## アクセシビリティ用カスタム エージェントをレビューする

アクセシビリティ用のカスタム エージェントがすでに作成されています。内容を確認して、Copilot をどのように導くかを理解しましょう。

Codespace に戻り、ターミナルを開いて、アクセシビリティ作業用に `main` から新しいブランチを作成します (演習 3 のフィルタリング PR とは分けておきます)。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md` を開きます。
2. `name` と `description` フィールドが含まれる YAML frontmatter を確認します。

> [!CAUTION]
> `name` と `description` を含む frontmatter は、カスタム エージェントに必須です。

3. 続くセクションを読み、次の内容を確認します。
   - アクセシブルな Web サイトのコード生成時に担う主な責任。
   - アクセシビリティのベスト プラクティス。
   - HTML、CSS、JavaScript のコード例。
   - よくある問題や間違い。

## Copilot Chat でカスタム エージェントを使う

VS Code では、`.github/agents` で定義されているすべてのカスタム エージェントが Copilot Chat ビュー下部の agent ドロップダウンに表示されます。カスタム エージェントを選択すると、その instruction とツールを使うチャット セッションが開始します。

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開き、**New Chat** を選択して新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な箇所で手順を説明します。

1. Chat ビューの agent ドロップダウンで、まだ選択されていない場合は **Agent** を選択します。

   ![Chat ビューで agent picker を選択する画面](../../../_images/shared-chat-mode-selector.png)

2. Chat ビューの下部にある agent ドロップダウンを選択します。現在の agent が表示されます (既定では **default**)。
3. 利用可能なエージェントの一覧から **Accessibility agent** を選択します。
4. 次のプロンプトをアクセシビリティ エージェントに送信します。

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. Copilot Chat がコードベースを調べ、変更を提案してプロジェクト ファイルを編集します。編集ごとに、ファイル パスとレビューできる差分がチャット内に表示されます。
6. エージェントが変更した作業セットに合わせて、**Files changed** の表示が更新されます。

> [!NOTE]
> この作業には数分かかります。Copilot は Astro コンポーネント、CSS、関連するテストなどの既存ファイルを編集し、リポジトリに実際の変更を加えます。

次の演習では、作業中の変更をレビューしてエージェントを誘導します。

## まとめと次のステップ

このレッスンでは、特定のタスクや分野に合わせた GitHub Copilot の[カスタム エージェント][custom-agents]について学びました。カスタム エージェントにチームの専門知識と標準をまとめ、Copilot が作業をより効果的に進められるようにできます。

次の内容を確認しました。

- カスタム エージェントの定義方法。
- Copilot Chat の agent mode でカスタム エージェントを使う方法。

次は[エージェントの作業を監視して誘導][next-lesson]します。同じセッションで変更を確認し、ライト モードの切り替え機能を追加します。

## リソース

- [カスタム エージェントについて][custom-agents]
- [IDE でカスタム エージェントを作成する][creating-custom-agents-ide]
- [VS Code のカスタム エージェント][custom-agents-vscode]
- [カスタム エージェントの構成][custom-agents-config]
- [Awesome Copilot のカスタム エージェント][awesome-copilot-agents]

---

| [← 前のレッスン: Playwright MCP サーバーで機能をテストする][previous-lesson] | [次のレッスン: エージェントを監視して管理する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents

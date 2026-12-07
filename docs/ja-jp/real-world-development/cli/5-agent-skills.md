---
title: "レッスン 5 - quality-checks skill をカスタマイズして使う"
description: "既存の quality-checks skill を確認し、報告形式をカスタマイズして、フィルタリング機能を検証するために使います。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

コードを書くことだけが開発ではありません。手動でコードの動作を確認し、instruction file を使って標準に従わせました。テストや lint、継続的インテグレーション (CI) の他の作業はどうでしょうか。

このようなタスクには、**agent skill** が適しています。skill を使うと、こうした操作を適切に実行する方法を Copilot に伝えられます。

このレッスンでは、次のことを行います。

- 既存の `quality-checks` skill を確認します。
- 結果の報告形式をカスタマイズします。
- skill を再読み込みして実行します。

## シナリオ

Tailspin Toys では、ユニット テスト、lint、型チェックに `quality-checks` skill を使います。結果を読みやすくするため、報告形式を改善したいと考えています。

## Instruction、スクリプト、リソース

Agent skill は、再利用可能なタスクの instruction、実行可能なスクリプト、関連リソースをまとめたもので、エージェントが必要に応じて読み込みます。基本的には、skill と同じ名前のフォルダーと、その中にある `SKILL.md` で構成されます。Markdown には、skill の名前と説明を定義する frontmatter、skill の概要、呼び出すタイミングのガイダンスを記述します。フォルダーには、skill が使うスクリプトやその他のリソース用のサブフォルダーを追加できます。

> [!NOTE]
> skill に追加のフォルダーやファイルは必須ではありません。Tailspin Toys の `quality-checks` skill は、プロジェクトにある既存のコマンドを使うため、`SKILL.md` のみで構成されています。

skill はプロジェクトの `.github/skills` に配置してチームで共有および再利用できるようにするか、ユーザー用の `~/.copilot/skills` フォルダーに配置できます。

## skill を確認する

Tailspin Toys チームがユニット テスト、lint、型チェックの実行用に作成した `quality-checks` skill を確認しましょう。

1. Codespace に戻ります。Codespaces エディターで `.github/skills/quality-checks/SKILL.md` を開きます。
2. 先頭の `name` と `description` を読みます。`description` は、Copilot が skill を呼び出すタイミングを理解するために使います。
3. instruction を読み、テストと lint の手順をどのように案内しているか確認します。
4. まだ **Results output formatting** セクションがないことを確認します。

## 変更前に skill を実行する

Copilot CLI から直接 skill を呼び出すことも、自然言語を使うこともできます。3 つのチェックを実行するよう Copilot に依頼しましょう。

1. フィルタリングの会話に戻り、Interactive モードであることを確認します。
2. 次のプロンプトを送信します。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 作業の最後に生成されるレポートを確認します。

## レポートをカスタマイズする

実行した内容、成功したかどうか、ツールが実際に報告した内容がわかる、より良いレポートを作成しましょう。skill を更新して、その形式で報告するようにします。

1. `.github/skills/quality-checks/SKILL.md` に戻ります。
2. ファイルの最後に次のセクションを追加します。

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. ファイルは自動的に保存されます。

## 更新した skill を実行する

変更を加えたので、実際に動かしてみましょう。Copilot CLI は、会話を再起動せずに編集した skill を再読み込みできます。

1. 次のコマンドを入力します。

   ```plaintext
   /skills reload
   ```

2. 前と**まったく同じプロンプト**を使います。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後のレポートを読み、最初のレポートと比較します。

## まとめと次のステップ

既存の agent skill をカスタマイズして使いました。このレッスンでは、次のことを行いました。

- ユニット テスト、lint、型チェック用の `quality-checks` skill を確認しました。
- 結果の報告形式をカスタマイズしました。
- skill を再読み込みして実行しました。

この変更はフィルタリング機能の PR に含めます。次は、[Playwright MCP サーバー][next-lesson]を使って Copilot がサイトを直接操作できるようにします。

## skill のその他の例

コミュニティによる次の例は参考資料です。追加の作業ではありません。

- [Agent Skills 仕様][skill-spec]
- [コントリビューション ワークフロー: `make-repo-contribution`][contribution-example]
- [要件ドキュメント: `prd`][prd-example]
- [図とエクスポート スクリプト: `drawio`][drawio-example]
- [ブラウザー テスト: `webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing

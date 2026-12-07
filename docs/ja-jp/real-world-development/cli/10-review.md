---
title: "レッスン 10 - 振り返りと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプルリクエスト、再利用可能なカスタマイズ、追加リソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使って、Tailspin Toys の一連のワークフローに取り組みました。具体的には、次のことを行いました。

- Codespace を準備し、Copilot CLI をインストールして、プロジェクトを確認し、事前に登録されたフィルタリング issue を見つけました。
- 星評価を追加し、転送されたブラウザーで結果を確認して、最初のプルリクエスト (PR) を手動でマージしました。
- フィルタリング issue を起点に、Plan モードで方針を決め、Autopilot モードで実装し、Interactive モードでレビューしました。
- カスタム instruction でエージェントを導き、既存の `quality-checks` skill をカスタマイズして、ユニット テスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーでフィルタリングを試しました。
- 品質保証 (QA) カスタム エージェントを作成して選択し、要件、カバレッジ、skill の結果、ブラウザーで得た証拠を評価しました。
- フィルタリング全体の変更をレビューし、フィルタリング PR に Agent Merge を許可しました。
- コンテキスト、モデル、共有、任意のクラウドへの委任に使える slash コマンドを確認しました。

## リリースしたもの

このワークショップには、更新された `main` からそれぞれ別のブランチで進める 2 つの PR があります。

1. **星評価:** 既存の `starRating` と、評価がないことを示す状態をゲーム カードに表示します。
2. **フィルタリングと品質ワークフロー:** フィルタリングを実装し、instruction を更新して機能に適用し、`quality-checks` のレポートをカスタマイズし、QA プロファイルを作成して、関連するテストを追加します。

フィルタリングの計画から PR の作成までは、同じ会話とブランチを使いました。ワークショップを簡潔にするため、作業を 1 つの PR にまとめました。

## さまざまな検証方法

自動テスト、自分で行うブラウザーの確認、MCP 経由の Copilot によるブラウザー操作など、複数の方法でコードを確認しました。`quality-checks` skill はユニット テスト、lint、型チェックを実行し、新しい形式で報告しました。PR を作る前に QA が要件とテスト カバレッジをレビューし、それらの結果をまとめました。

追加するテストは、実際の不足を埋めるものである必要があります。QA の実行結果に新しいテストが不要と示されても、問題ありません。マージを許可する前に、コードと根拠を確認してください。変更があった場合は、影響を受ける根拠を再確認します。

## ベスト プラクティス

Copilot に与えるコンテキストとツールが、作業内容を左右します。このワークショップでは、instruction を更新し、skill をカスタマイズし、QA プロファイルを作成し、MCP サーバーを構成しました。これらのカスタマイズは会話をまたいで再利用し、チームのニーズに合わせて調整できます。instruction は標準を定め、skill は繰り返し実行するタスクを記述し、カスタム エージェントは専門家の役割を定義し、MCP サーバーは外部ツールに接続します。エージェントの要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合わせて**モードとモデル**を選びます。作成前の検討には **Plan**、目的を絞った変更に取り組みながら確認するには **Interactive**、範囲を明確にしたタスクには **Autopilot** を使います。定型的な編集にはより高速なモデル、複雑な作業にはより高性能なモデルを選びます。

インフラストラクチャと同じくらい、コンテキストも重要です。何を作るか、なぜ必要か、どのように作るかを明確に説明すると、出力が大きく変わります。

## さらに試す

主要なワークフローを学びました。Copilot CLI で試せる機能をいくつか紹介します。

- `/review` で、コード レビュー エージェントに変更を分析してもらいます。
- `/rubber-duck` で、問題について対話し、別の視点を得ます。
- `/fleet` で、独立したサブタスクを並行して調整します。
- `/worktree` で、別のタスクを分離します。
- `/delegate` で、タスクを Copilot cloud agent に送信します。

## 次のステップ

ツールの使い方を上達させるには、実際に使い続けるのが一番です。製品コード、趣味のコード、いつか作ろうと思いながら手をつけていなかった小さなアプリなどで試してください。学んだことをチームと共有し、チームからも学びましょう。そして、ドキュメントも確認してください。

ターミナルから Tailspin Toys を拡張する場合は、任意の[Foundry Backer Concierge シリーズ][foundry]に進みます。別の環境を試すには、[VS Code ワークショップ][vscode]、[GitHub Copilot アプリ ワークショップ][app]、または[Copilot cloud agent ワークショップ][cloud]を確認してください。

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

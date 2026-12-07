---
title: "レッスン 8 - 機能 PR を作成してマージする"
description: "フィルタリング、instruction、skill の更新、QA プロファイル、テストをまとめてレビューし、PR を作成して Agent Merge を使います。"
authors:
  - geektrainer
lastUpdated: 2026-10-22
---

フィルタリングの実装、instruction の更新、skill の更新、品質保証 (QA) プロファイル、テストはすべて 1 つのブランチに保存されています。まとめてレビューし、プルリクエストを開きましょう。星評価のプルリクエスト (PR) は自分でマージしました。今回は **Agent Merge** に PR の処理を任せます。

> [!NOTE]
> 通常は機能、instruction の更新、skill の更新、QA エージェントを複数の PR に分けます。ワークショップを簡潔にするため、フィルタリングと品質のワークフロー全体を 1 つのセッションとブランチで進め、この PR にまとめました。

このレッスンでは、次のことを行います。

- Agent Merge とは何か、マージのライフサイクルをどう自動化するかを学びます。
- 機能 PR 全体と検証の証拠を確認します。
- レビュー後にのみ Agent Merge を許可し、PR がマージされたことを確認します。

## シナリオ

フィルタリングのワークフローを通じて、Copilot で機能を計画、実装、検証しました。Tailspin Toys では、マージの許可を開発者の管理下に置いたまま、残りの PR 作業を自動化したいと考えています。

## Agent Merge について

**Agent Merge** を使うと、GitHub Copilot app でプルリクエストをマージするために必要な残りの作業を自動化できます。有効にすると、app のセッションがプルリクエストを読み取り、失敗した継続的インテグレーション (CI) チェックの修正、レビュー コメントへの対応、必要に応じた rebase など、マージをブロックしている問題に取り組みます。GitHub が許可するとすぐにマージします。バックグラウンドで実行され、app を再起動しても継続し、プルリクエストがマージされると自動的に停止します。

これまでは自分で **Merge pull request** を選択していました。Agent Merge にその役割を任せられますが、コードの編集やマージには引き続き明示的な許可が必要です。マージを許可する前に、許可された操作と作業をレビューしてください。

## Agent Merge で PR を管理する

すべてのコードを作成してレビューしたら、Agent Merge に PR の処理を任せましょう。

1. agent picker で **Default agent** を選択します。
2. **Create PR** の横にあるドロップダウンを選択します。
3. **Agent Merge** を選択します。ボタンが **Agent Merge** に変わります。
4. **Agent Merge** ボタンを選択して処理を開始します。ドロップダウンの選択だけでは開始されません。

Agent Merge の処理が始まります。次のことを行います。

- タイトルと説明を付けてプルリクエストを作成します。
- issue からセッションを開始した場合は、説明の本文で関連する issue を参照します。
- ターゲット ブランチへの rebase や、マージ競合への対処を行います。
- CI を監視して、すべてのチェックが成功することを確認します。
- 他の開発者や Copilot code review からのフィードバックがないか PR を監視し、コメントを解決するために変更を加えます。
- 必要に応じて、すべて成功した後に PR を自動的にマージします。

すべてのチェックが成功したら、Agent Merge に PR もマージしてもらいましょう。

5. マージを許可する前に、PR の差分と検証の証拠をレビューします。
6. **Agent Merge** の横にあるドロップダウンを選択します。
7. **Merge pull request** の横にチェックが付いていることを確認します。
8. エージェントにマージを明示的に依頼します。

    ```plaintext
    Merge the PR once all required checks and approvals pass. Do not bypass repository protections.
    ```

9. 処理の進行状況を確認し、報告されたブロッカーがあれば解決します。続行前に、PR の状態が **Merged** になっていることを確認します。マージの許可が有効になったことや、エージェントが動作中であることは、マージ完了の確認にはなりません。

> [!IMPORTANT]
> Agent Merge は、リポジトリの保護や権限不足を回避しません。続行前にそれらのブロッカーを解決してください。

## まとめと次のステップ

コードの生成、テストと検証、プルリクエストの処理など、開発プロセスのいくつかの部分を自動化しました。このレッスンでは、次のことを行いました。

- Agent Merge とは何か、マージのライフサイクルをどう自動化するかを学びました。
- 機能 PR 全体と検証の証拠を確認しました。
- レビュー後にのみ Agent Merge を許可し、PR がマージされたことを確認しました。

次は、[既存の Canvas を使い、トリアージ Canvas を作成][next-lesson]して、エージェントと一緒に作業を調べ、計画し、視覚化する方法を確認します。

## リソース

- [GitHub Copilot app で issue とプルリクエストを管理する][managing-issues-prs]
- [GitHub Copilot app について][about-copilot-app]

[next-lesson]: ../9-canvases/
[managing-issues-prs]: https://docs.github.com/copilot/how-tos/github-copilot-app/managing-issues-and-pull-requests
[about-copilot-app]: https://docs.github.com/copilot/concepts/agents/github-copilot-app

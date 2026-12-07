---
title: "演習 4 - エージェントを監視して管理する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

前のいくつかの演習では、Copilot cloud agent にユーザー エクスペリエンスの改善や機能追加に関する 3 つのタスクを依頼しました。cloud agent は非同期かつ自律的に作業しますが、タスクを監視することも重要です。

GitHub.com の[agents ページ][agents-page]など、cloud agent に割り当てたタスクを管理するツールがいくつもあります。この mission control では、オープンなプルリクエスト (PR) があるすべてのエージェント タスクを確認できます。実行された操作を調べたり、進行中のセッションを誘導したりできます。

このレッスンでは、次のことを行います。

- cloud agent のタスクを監視するために agents ページを確認します。
- 進行中のセッションを誘導し、機能の追加を依頼します。

## シナリオ

エージェントにハイ コントラスト モードを依頼した後、チームはライト モードも追加するよい機会だと考えました。サイトのスタイルを更新し、切り替え機能を追加する作業を進めているため、同時に実装するのが合理的です。ハイ コントラストに加えてライト モードも追加されるよう、エージェントの作業を誘導します。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたすべてのタスクの現在の状態を確認しましょう。

1. [Copilot agents ページ](https://github.com/copilot/agents)に移動します。
2. メイン ペインと左ペインのタスク一覧を確認します。次のような、Copilot に割り当てたタスクが表示されます。
   - コードベースのドキュメントを更新する。
   - ゲーム変更用の API を生成する。
   - Web サイトにハイ コントラスト モードを追加する。
3. 実行中のタスクを選択し、Copilot が実行した作業を確認します。次のような手順が含まれます。
   - リポジトリからコードをチェックアウトする。
   - Copilot 用の環境を作成する。
   - MCP サーバーを設定する。
   - 割り当てられたタスクを完了するためにさまざまな処理を行う。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や作業方法によって異なります。

4. 右側に表示されるプルリクエスト (PR) ペインも確認します。PR と変更されたファイルを確認し、さらに監視できます。

## Cloud agent を誘導する

実行中のタスクを確認したので、Copilot がハイ コントラスト モードに取り組んでいる間にライト モードのトグルも追加するよう依頼します。

1. ハイ コントラスト モードの追加に関するセッションを選択します。正確なタイトルは、Copilot が使った名前と作業状況によって異なります。

   ![mission control に表示されたアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業を開始したことが表示されるまで、数分間セッションを確認します。以下のようなメッセージが表示されたら作業開始です。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![agents ページの cloud agent タスクで、作業中のセッションを誘導するダイアログを示す画面](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に取り込むことを確認します。

## Copilot の作業を待つ

前と同じように、Copilot は更新されたタスクに取り組みます。プロンプトを送信したときに実行中だった手順を終えると、新しい要望を作業の流れに取り込みます。

今回も数分かかります。これまでに学んだことを振り返りましょう。

## まとめと次のステップ

このレッスンでは、Copilot agents ページを確認しました。GitHub Copilot cloud agent のタスクを監視して誘導する中心的な場所です。この mission control で、進行中と完了済みのタスクを追跡し、作業をレビューし、進行中のタスクの範囲を変更したり追加のガイダンスを提供したりできます。

次のことを確認しました。

- cloud agent のタスクを監視するために mission control と agents ページを使いました。
- 進行中のセッションを誘導して、機能追加を依頼しました。

Copilot がアクセシビリティ機能の作業を終えたら、次は[Copilot が作成したプルリクエストを反復して改善][next-lesson]します。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタム エージェントについて][custom-agents]

---

| [← 前のレッスン: カスタム エージェント][previous-lesson] | [次のレッスン: Copilot の作業を反復する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents

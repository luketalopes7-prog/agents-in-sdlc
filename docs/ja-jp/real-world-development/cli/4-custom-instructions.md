---
title: "レッスン 4 - カスタム instruction で Copilot を導く"
description: "リポジトリの instruction を確認し、ドキュメント標準を追加して、フィルタリングのコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進める必要があるなら、そのガイダンスを Copilot が利用できるようにしましょう。[instruction file][instruction-files] では、必要なコードだけでなく、その構成方法も説明できます。フィルタリング機能を作成したので、Copilot が使った instruction を確認し、ドキュメント標準を追加して、コードに適用します。

このレッスンでは、次のことを行います。

- リポジトリの instruction とパス単位の instruction file が、エージェントにどう渡されるかを確認します。
- コーディング標準に従うよう instruction file を更新します。
- instruction file がコードに与える影響を確認します。

## シナリオ

優れた開発チームである Tailspin Toys には、開発プラクティスに関するガイドラインと要件があります。たとえば、次のような内容です。

- コメントでは、コードの内容を言い換えるのではなく、意図や自明ではない判断を説明します。
- `db/` と `src/lib/` にあるエクスポートされた関数には、目的、パラメーター、戻り値を説明する TSDoc/JSDoc を記述します。`db` を引数として注入できる場合は、その引数についても記述します。
- 再利用可能な Astro コンポーネントには `Props` の契約を記述し、関連するコードを変更するときはコメントも最新の状態にします。
- 既存の書式設定と lint のガイダンスを維持します。

instruction file を使い、Copilot がこれらのプラクティスに沿って作業できるよう必要な情報を提供します。

## Instruction file

カスタム instruction を使うと、コンテキストや設定を Copilot に伝え、コーディング スタイルや要件を理解したうえでコードを提案できるようになります。コーディング規約、ライブラリ、コメントの書き方などを指定できます。リポジトリ全体に適用する instruction と、特定のファイル種別を対象にした instruction を作成できます。

instruction file には 2 種類あります。

- `.github/copilot-instructions.md` は、リポジトリへの**すべて**のリクエストで Copilot に送られる単一の instruction file です。ほとんどのリクエストに関係するプロジェクト レベルの情報を含めます。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイル種別、タスクに関するガイドラインを提供します。

> [!NOTE]
> その他の instruction 形式のサポート状況は、環境によって異なります。特定の形式に依存する前に、[カスタム instruction のサポートに関するリファレンス][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム instruction file を確認する

スターター プロジェクトには、すでに instruction file が用意されています。変更を加える前に、既存のファイルを確認して影響を見てみましょう。

1. Codespace に戻ります。
2. Codespaces のエディターで (ターミナルではなく) `.github/copilot-instructions.md` を開きます。
3. プロジェクトの簡潔な説明とコーディング ガイダンスを確認します。この instruction は、このリポジトリでの Copilot とのすべてのやり取りに適用されます。
4. `.github/instructions` フォルダーを開いて、ファイルを確認します。Astro ファイル、Drizzle データ レイヤー、テストなどに関する instruction があります。
5. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドが、instruction の適用対象を決める glob を指定しています。
6. `.github/instructions/drizzle.instructions.md` を開き、他の instruction file やプロジェクト内の既存ファイルへのリンクを確認します。これにより大きな instruction を小さな再利用可能なファイルに分け、Copilot が参考にできる例を示せます。

## instruction file を更新してチームのガイダンスに合わせる

すでにあるファイルは有用ですが、改善できる点があります。新たに生成する TypeScript に TSDoc コメントを追加するよう、中核となる `copilot-instructions.md` を更新します。

1. `.github/copilot-instructions.md` で、35 行目付近にある **Code formatting guidance** セクションを見つけます。
2. 最後の箇条書きとして、次の項目を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新したガイダンスを使う

Copilot CLI は、会話の開始時にリポジトリの instruction を読み込みます。instruction を保存したら、フィルタリングのコンテキストを保ったまま会話を終了して再開し、Copilot が新しいガイダンスを読み込めるようにします。

1. フィルタリングの会話が開いている場合は、`/exit` を入力して閉じます。Copilot CLI は会話を自動的に保存します。
2. `game-filters-cli` ブランチのリポジトリ ルートから、保存した会話を再開します。

   ```bash
   copilot --resume
   ```

   指示された場合はフィルタリングの会話を選び、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. 更新したガイダンスを適用するよう Copilot に依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。新しい TSDoc コメントが追加され、コードの説明が正確であることを確認します。

## まとめと次のステップ

Copilot がこのプロジェクトの instruction file からコンテキストを取得する方法を確認し、ドキュメント標準を適用しました。具体的には、次のことを行いました。

- リポジトリの instruction とパス単位の instruction file が、エージェントにどう渡されるかを確認しました。
- コーディング標準に従うよう instruction file を更新しました。
- instruction file がコードに与える影響を確認しました。

次は、[再利用可能な quality-checks skill をカスタマイズして実行][next-lesson]し、lint とテストが一貫して実行されるようにします。

## リソース

- [Copilot CLI のカスタム instruction を追加する][instruction-files]
- [カスタム instruction のサポート][custom-instructions-support]
- [効果的なカスタム instruction を作成するためのベスト プラクティス][instructions-best-practices]
- [Awesome Copilot — instruction file などのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/

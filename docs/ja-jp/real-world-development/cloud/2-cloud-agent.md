---
title: "演習 2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム指示][previous-lesson] |
|:--|

技術的負債に悩んでいない Organization はほとんどありません。未解決のセキュリティ問題、更新が必要なレガシーコード、実装する時間がなくバックログに残った機能リクエストなど、さまざまです。GitHub Copilot の cloud agent は、コードの更新や機能の追加などを自律的に実行できます。作業が完了すると、人間の開発者がレビューできるドラフト PR を作成します。面倒な作業を任せて開発を加速し、開発者がより重要な作業に集中できるようになります。

Copilot cloud agent を使って、次のことを確認します。

- コード生成環境のカスタマイズ
- 操作を安全に行う方法
- 適切に範囲を定めた Issue の重要性
- Copilot への Issue の割り当て

## シナリオ

Tailspin Toys には解決したい技術的負債があります。最初のサイトを作成した業務委託先がドキュメントを適切に整備しなかったため、ドキュメントがほとんどありません。まず、アプリケーションのエクスポートされたすべての関数に TSDoc のドキュメントコメントを追加します。

さらに、デザインチームはゲームを見つけやすくしたいと考えています。各ゲームの詳細ページに、同じカテゴリーのほかのゲームを表示し、閲覧を続けられるようにします。まだ完成度の高い実装は必要なく、UX の受け入れテストに使えるものを求めています。この作業は現在ブロッカーですが、優先度の高い Issue がほかにあります。

こうした作業は優先度を下げられがちで、Copilot cloud agent に割り当てるのに適しています。Copilot cloud agent が非同期に作業する間、開発者はほかの作業に集中できます。その後、戻って成果をレビューし、要件が満たされていることを確認できます。

## GitHub Copilot cloud agent の概要

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) は、人間の開発者と同様にバックグラウンドで作業できます。たとえば、[GitHub Issue を Copilot に割り当てる][assign-issue]方法があります。割り当てると、Copilot は進捗を記録するドラフトプルリクエストを作成し、環境をセットアップして、作業を開始します。作業中でも完了後でも、Copilot のセッションを確認できます。提案された解決策のレビュー準備が整うと、プルリクエストで通知されます。

## 適切な範囲の指示が重要な理由

GitHub Copilot に魔法はありません。考える作業を省略できるわけではありません。一見簡単に見える操作にも、掘り下げると複雑な面があります。そのため、[Copilot cloud agent に依頼する作業の範囲を慎重に決めてください][cloud-agent-best-practices]。AI ペアプログラマーとして扱い、段階を踏み、学び、試しながら調整します。生成 AI を導入しても、ソフトウェア開発の基本は変わりません。

## このリポジトリのカスタム指示

前の演習では、カスタム指示と Copilot への影響を確認しました。カスタム指示のハンズオンを完了していれば `.github/copilot-instructions.md` を実際に確認しています。まだの場合は、ここで簡単に見てみましょう。Copilot cloud agent に作業を割り当てる前に、このリポジトリにすでに含まれている指示ファイルを読み取り専用で確認しておくと、後でその影響を確認できます。

GitHub の Web UI でリポジトリを開くか、Codespace を起動して、次のファイルを確認します。

- `.github/copilot-instructions.md` — **Code standards** セクション、特に TypeScript の規約と TSDoc のドキュメントコメントに関する要件を確認します。
- `.github/instructions/unit-tests.instructions.md` — `applyTo` フロントマターで、指示の対象が `**/*.test.ts` ファイルに限定されていることを確認します。

次のセクションで `Code lacks documentation` Issue を cloud agent に割り当てるときは、作成されたプルリクエストに TSDoc のドキュメントコメント、TypeScript の規約、コメントヘッダーが反映されているか確認してください。後の演習で PR をレビューするときに、改めて説明します。

## Copilot cloud agent の開発環境を設定する

誰が作業する場合でも、コードを作成するには通常、適切な状態を整えるための環境やセットアップスクリプトが必要です。ソフトウェアエンジニアのように作業する Copilot にタスクを割り当てる場合も同様です。

Cloud agent は、作業環境として [GitHub Actions][github-actions] を使います。`.github/workflows/copilot-setup-steps.yml` に設定した[専用のセットアップワークフロー][setup-workflow]を作成すると、作業開始前に実行するツールや依存関係をカスタマイズできます。ラボをスムーズに進められるよう、事前に設定されています。単一の Astro アプリのために、Node.js、プロジェクトの依存関係、エンドツーエンドテスト用のブラウザーバイナリ、マイグレーションと初期データ投入済みの SQLite データベースを Copilot が利用できるようにします。

```yaml
name: "Copilot Setup Steps"

# リポジトリの「Actions」タブからセットアップ手順をテストできます。
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # 必要な手順に対して、可能な限り最小の権限を設定します。Copilot の操作には専用のトークンが付与されます。
    permissions:
      # セットアップ手順の一部としてリポジトリをクローンする場合 (依存関係のインストールなど) は `contents: read` 権限が必要です。セットアップ手順でリポジトリをクローンしない場合、手順の完了後に Copilot が自動的にクローンします。
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # フロントエンド / アプリのセットアップ — Node.js (アプリ全体が Astro + Drizzle/libSQL になりました)
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # ビルドとテストに必要なデータが入るよう、ローカル SQLite データベースをマイグレーションして初期データを投入します。
      - name: Set up the database
        run: npm run db:setup
```

一般的な GitHub ワークフローファイルと同じように見えますが、重要な点がいくつかあります。

- `copilot-setup-steps` という 1 つのジョブがあります。このジョブは、Copilot がプルリクエストの作業を始める前に GitHub Actions で実行されます。
- `workflow_dispatch` トリガーが設定されています。リポジトリの **Actions** タブからワークフローを手動実行できます。Copilot の実行を待つことなく、正常に動くかテストできます。

## ドキュメントを追加する

誰もがドキュメントの重要性を理解していますが、情報が古かったり、ドキュメントがまったくなかったりするプロジェクトは少なくありません。こうした技術的負債は放置されがちで、生産性を下げ、コードベースの保守や新しい開発者の受け入れを難しくします。Copilot はドキュメントの作成を得意としているため、cloud agent に割り当てるのに適した Issue です。バックグラウンドで必要なドキュメントを作成してもらい、後の演習でその成果をレビューします。

1. 新しいブラウザータブで github.com のリポジトリを開きます。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue のダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Code lacks documentation` と入力します。
6. **Description** に次の内容を入力します。

    ```plaintext
    関数やメソッドには、必要に応じて目的を説明する TSDoc のドキュメントコメントを含めることが、Organization の要件です。しかし、最近の更新ではこの標準が守られていません。動作を明確にするドキュメントコメントが含まれるよう、既存のコードを更新する必要があります。
    ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択して、割り当てダイアログを開きます。

  ![Issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

  ![Copilot の割り当ての詳細](../../../_images/ex4-assign-copilot-details.png)

10. **Pull Requests** タブを選択します。
11. 新しく作成されたプルリクエスト (PR) を開きます。タイトルは `[WIP]: Code lacks documentation` のようになります。PR が一覧に表示されない場合は、少し待ってからブラウザーを更新してください。
12. 数分後、Copilot が TODO リストを作成したことを確認できます。

> [!NOTE]
> Copilot の TODO リストが PR に表示されるまで数分かかることがあります。Copilot は先ほど説明したワークフローを実行して環境を作成し、プロジェクトを分析して、問題に取り組む方法を決めています。

13. TODO リストと、実行するタスクを確認します。
14. プルリクエストのタイムラインを下にスクロールし、Copilot が Issue の作業を開始したことを示す更新を確認します。
15. **View session** ボタンを選択します。

  ![Copilot のセッションビュー](../../../_images/ex4-view-session.png)

> [!CAUTION]
> 更新されたインジケーターを表示するには、ウィンドウの更新が必要な場合があります。

16. ライブセッションをスクロールして、Copilot の作業を確認します。コードを調査して状態を把握し、計画を考えて、コードを作成する様子を確認できます。

完了まで数分かかる場合があります。Copilot cloud agent の主な目的は、非同期に作業して、ほかの作業に集中できるようにすることです。この機能を活用するため、もう 1 つの作業を Copilot cloud agent に割り当て、その間にアプリケーションの機能を追加するコードを作成します。

## ゲーム詳細ページに関連ゲームのセクションを追加する

前述のとおり、GitHub Copilot cloud agent の大きな利点は、作業を分担できることです。デザインチーム向けの関連ゲームのセクションを追加する作業に時間がかからないとしても、その時間をほかの作業に使えます。Copilot cloud agent に割り当ててみましょう。

1. github.com のリポジトリに戻ります。
2. **Issues** タブを選択します。
3. **New issue** を選択して、新しい Issue のダイアログを開きます。
4. **Blank issue** を選択します。
5. **Title** に `Show related games on the game details page` と入力します。
6. **Description** に次の内容を入力します。

    ```markdown
    ゲームの詳細ページに関連ゲームを表示して、ゲームを探しやすくしたいと考えています。デザインチームは UX を確認し、受け入れテストを行う予定です。要件は次のとおりです。

   - 指定されたゲームを除き、同じカテゴリーのほかのゲームを返すデータアクセスヘルパーを `src/lib/` に追加する
   - そのヘルパーを使う「Related games」セクションをゲーム詳細ページに表示する
   - 関連ゲームがない場合に対応する
   - 新しいヘルパーのユニットテストを作成する
   - PR を作成する前に、すべてのテストが成功することを確認する
    ```

7. **Create** を選択して Issue を作成します。
8. 右側の **Assign to Copilot** を選択して、割り当てダイアログを開きます。

  ![Issue に Copilot を割り当てる画面](../../../_images/shared-assign-copilot.png)

9. **Assign** を選択します。

まもなく、Issue の最初のコメントに 👀 が表示され、Copilot が作業を始めたことがわかります。

![目の絵文字で Issue の作業中であることを示す Copilot](../../../_images/ex4-issue-eyes-emoji.png)

Copilot は 2 つ目の依頼に取り組んでいます。Copilot cloud agent はソフトウェアエンジニアと同じように作業するため、常に監視する必要はありません。完了後にレビューすればよいので、ここではカスタムエージェントの作成と使用に進みます。

## まとめと次のステップ

[GitHub Copilot cloud agent][copilot-agents] を確認しました。cloud agent に Issue を割り当てると、非同期で作業を進めてもらえます。技術的負債の解消、新しい機能の作成、別のフレームワークへのコード移行などに活用できます。

次の概念を学びました。

- コード生成環境のカスタマイズ
- 操作を安全に行う方法
- 適切に範囲を定めた Issue の重要性
- Copilot への Issue の割り当て

cloud agent がバックグラウンドで作業する間に、カスタムエージェントの作成と使用に進みます。[Copilot cloud agent は MCP サーバーも使用できます][cloud-agent-mcp]。前のモジュールで確認したカスタム指示も利用できます。

## リソース

- [Copilot cloud agent について][copilot-agents]
- [GitHub Issue を Copilot に割り当てる][assign-issue]
- [Copilot cloud agent のセットアップワークフローに関するベストプラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions

---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 つのプルリクエスト、再利用できるカスタマイズ、参考資料を振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使い、Tailspin Toys の一連のワークフローに取り組みました。次のことを行いました。

- Codespace を準備し、Copilot CLI をインストールし、プロジェクトを確認して、事前に用意されたフィルター機能の Issue を見つけました。
- 星評価を追加し、転送されたブラウザーで結果を確認して、最初のプルリクエスト (PR) を手動でマージしました。
- フィルター機能の Issue から開始し、Plan モードで方法を決め、Autopilot モードで構築して、Interactive モードでレビューしました。
- カスタム指示でエージェントをガイドし、既存の `quality-checks` スキルをカスタマイズして、ユニットテスト、lint、型チェックを実行しました。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実際のブラウザーでフィルター機能を確認しました。
- QA カスタムエージェントを作成して選択し、要件、テスト範囲、スキルの結果、ブラウザーでの検証証拠を評価しました。
- フィルター機能全体をレビューし、その PR で Agent Merge を許可しました。
- コンテキスト、モデル、共有、オプションのクラウド委任に使うスラッシュコマンドを確認しました。

## 提供したもの

このワークショップでは、更新済みの `main` から、それぞれ独立したブランチを使って 2 つの PR を作成しました。

1. **星評価:** 既存の `starRating` と未評価であることを示す表示を、ゲームカードに追加しました。
2. **フィルター機能と品質確認のワークフロー:** フィルター機能を実装し、指示を更新して機能に適用し、`quality-checks` のレポートをカスタマイズし、QA プロファイルを作成して、関連するテストを追加しました。

フィルター機能の計画から PR の作成まで、同じ会話とブランチを使いました。ワークショップを効率よく進めるため、作業を 1 つの PR にまとめました。

## さまざまな検証方法

自動テスト、自分でのブラウザー確認、MCP を通じた Copilot のブラウザー操作など、複数の方法でコードを確認しました。`quality-checks` スキルはユニットテスト、lint、型チェックを実行し、カスタマイズした形式で報告しました。QA エージェントは、その結果を要件とテスト範囲のレビューと合わせて、PR の前に報告しました。

追加したテストで実際の不足が解消される必要があります。QA の実行で新しいテストが不要と判断される場合もあります。マージを許可する前に、コードと検証の証拠を確認してください。変更を加えた場合は、影響を受ける検証を再度実行します。

## ベストプラクティス

Copilot に与えるコンテキストとツールが、作業結果に影響します。このワークショップでは、指示を更新し、スキルをカスタマイズし、QA プロファイルを作成し、MCP サーバーを構成しました。これらのカスタマイズを会話間で再利用し、チームのニーズに合わせて調整してください。指示は標準を設定し、スキルは繰り返し実行するタスクを説明し、カスタムエージェントは専門的な役割を定義し、MCP サーバーは外部ツールに接続します。エージェントの要約だけでなく、実際の変更とツールの結果をレビューしてください。

タスクに合った**モードとモデル**を選びます。**Plan** は実装前に方法を考える場合、**Interactive** は対象を絞った変更に参加し続ける場合、**Autopilot** は範囲が明確なタスクに適しています。定型的な編集には速いモデルを、複雑な作業には高性能なモデルを選びます。

インフラストラクチャと同じくらい、コンテキストも重要です。何を作るか、なぜ作るか、どのように作るかを明確に説明すると、結果が大きく変わります。

## さらに確認する

中心的なワークフローは完了しました。Copilot CLI には、次のような機能もあります。

- `/review` はコードレビューエージェントに変更の分析を依頼します。
- `/rubber-duck` は問題について対話し、別の視点を得るのに役立ちます。
- `/fleet` は独立したサブタスクを並行して調整します。
- `/worktree` は別のタスクを分離します。
- `/delegate` は Copilot cloud agent にタスクを送信します。

## 次のステップ

どのツールでも、上達する最良の方法は使い続けることです。実際のコード、趣味のコード、何年も作ろうと思いながら手をつけていなかった小さなアプリなどで活用してください。チームと学んだことを共有し、お互いの経験から学びましょう。ドキュメントも引き続き確認してください。

ターミナルから Tailspin Toys を拡張したい場合は、オプションの [Foundry Backer Concierge シリーズ][foundry]に進みます。ほかの環境と比較するには、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、または [Copilot cloud agent ワークショップ][cloud]を確認してください。

## リソース

- [GitHub Copilot CLI について][about-cli]
- [Copilot CLI コマンドリファレンス][cli-reference]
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

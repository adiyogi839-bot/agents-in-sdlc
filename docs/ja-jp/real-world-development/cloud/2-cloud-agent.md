---
title: "演習2 - GitHub Copilotクラウドエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン：カスタム指示][previous-lesson] |
|:--|

ほとんどの組織には技術的負債があります。未解決のセキュリティ問題、更新が必要なレガシーコード、実装する時間がないためバックログに残っている機能要求などです。GitHub Copilotクラウドエージェントは、コードの更新や機能の追加などを自律的に実行できます。作業完了後、人間の開発者が確認できるドラフトプルリクエストを作成します。

この演習では、次のことを確認します。

- コード生成用の環境をカスタマイズする方法
- 操作を安全に実行する方法
- 明確にスコープを定義したIssueの重要性
- IssueをCopilotに割り当てる方法

## シナリオ

Tailspin Toysには対応すべき技術的負債があります。初期の作成者がドキュメントを残していないため、すべてのエクスポート関数にTSDocドキュメントコメントを追加することが最初の作業です。

また、デザインチームはゲームの詳細ページで関連ゲームを表示し、利用者が同じカテゴリ内のほかのタイトルを見つけられるようにしたいと考えています。現時点では完全な実装ではなく、UXの受け入れテストで使用できる形で十分です。

## GitHub Copilotクラウドエージェントの概要

[GitHub Copilotクラウドエージェント](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)は、人間の開発者と同様にバックグラウンドでタスクを実行できます。[GitHub IssueをCopilotに割り当てる](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)と、進行状況を追跡するドラフトプルリクエストを作成し、環境をセットアップして作業を開始します。提案された解決策を確認できる状態になると、プルリクエストで通知します。

明確にスコープを定義した指示を作成してください。クラウドエージェントは複雑な作業を段階的に実行するため、タスクを小さく明確な成果に分割し、開発者と同じように方針を検証します。

## ドキュメントを追加する

1. 新しいブラウザータブでリポジトリを開きます。
2. **Issues**タブを選択します。
3. **New issue**を選択し、新しいIssueダイアログを開きます。
4. **Blank issue**を選択します。
5. タイトルを`Code lacks documentation`に設定します。
6. 説明に次の内容を設定します。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. **Create**を選択します。
8. 右側で**Assign to Copilot**を選択します。

   ![IssueへのCopilot割り当て](../../../_images/shared-assign-copilot.png)

9. **Assign**を選択します。
10. 数分後、プルリクエストのタイトルが`[WIP]: Code lacks documentation`のようになることを確認します。
11. セッションボタンを選択して、Copilotがコードを調査し、計画を立てて作業を進める様子を確認します。

> [!NOTE]
> Todoリストが表示されるまで数分かかる場合があります。環境のセットアップ、プロジェクトの解析、タスクを解決するための計画策定が行われます。

## ゲーム詳細ページに関連ゲームを追加する

デザインチームの関連ゲーム機能も、Copilotクラウドエージェントに割り当てます。

1. リポジトリの**Issues**タブを開きます。
2. **New issue**を選択します。
3. タイトルを`Show related games on the game details page`に設定します。
4. 説明には、同じカテゴリのほかのゲームを返すデータアクセスヘルパー、関連ゲームセクション、関連ゲームがない場合の処理、新しいヘルパーの単体テスト、プルリクエスト前のテスト成功を含めます。
5. Issueを作成し、**Assign to Copilot**で割り当てます。

クラウドエージェントはバックグラウンドで作業を進めます。完了後、生成されたプルリクエストを確認します。

## まとめと次のステップ

このレッスンでは、クラウドエージェントへのIssue割り当て、環境セットアップ、非同期実行を確認しました。次は、カスタムエージェントを作成して利用します。[次のレッスン：カスタムエージェント][next-lesson]に進んでください。

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/

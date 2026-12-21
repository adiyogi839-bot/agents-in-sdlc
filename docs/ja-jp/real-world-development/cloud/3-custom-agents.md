---
title: "演習3 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

[カスタムエージェント][custom-agents-concept]を使用すると、開発ワークフロー内の特定のタスクや領域に合わせた専門的なAIアシスタントを作成できます。リポジトリの`.github/agents`フォルダーにMarkdownファイルを定義すると、Copilotに集中した指示、ベストプラクティス、コーディングパターン、ドメイン固有の知識を与えられます。チームの専門知識を再利用可能なエージェントとしてコード化できます。

カスタムエージェントは、プロジェクトの`.github/agents`フォルダーまたはグローバルな`~/.copilot/agents`にMarkdownファイルとして定義します。各ファイルには少なくとも`name`と`description`を含むYAMLフロントマターと、エージェントの動作や専門知識、指示を定義するMarkdownプロンプトがあります。

カスタムエージェントと[エージェントスキル][agent-skills-concept]には一部重なる部分があります。カスタムエージェントは作業担当者、スキルはツールと考えると区別しやすくなります。

> [!NOTE]
> カスタムエージェントの作成方法に唯一の正解はありません。環境やシナリオに合うものを見つけるため、テストと反復を行ってください。

## シナリオ

Tailspin Toysは、視覚的な能力や設定に関係なく、すべての利用者が利用できるサイトを目指しています。コントラスト不足からダークテーマが読みにくいというフィードバックを受け、デザインチームはオン・オフを切り替えられるハイコントラストモードの実装を依頼しました。

## アクセシビリティカスタムエージェントを確認する

1. codespaceで`.github/agents/accessibility.md`を開きます。
2. `name`と`description`を含むYAMLフロントマターを確認します。

> [!CAUTION]
> カスタムエージェントでは`name`と`description`を含むフロントマターが必須です。

3. アクセシブルなサイトを生成する際の責任、ベストプラクティス、HTML・CSS・JavaScriptの例、よくある落とし穴を確認します。

## Issueを作成して割り当てる

1. リポジトリに移動します。
2. **Issues**タブを選択します。
3. **New issue**を選択します。
4. タイトルを`Add high contrast mode to website`に設定します。
5. 説明に次の内容を設定します。

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

6. Issueを作成します。
7. **Assign to Copilot**を選択し、カスタムエージェントとして**Accessibility agent**を選択します。

   ![カスタムエージェントとアクセシビリティを選択したクラウドエージェントの割り当て画面](../../../_images/ex5-select-custom-agent.png)

8. **Assign**を選択します。

## まとめと次のステップ

カスタムエージェントは特定のタスクや領域に合わせた専門的なAIアシスタントです。チームの専門知識と標準を再利用可能なエージェントとして定義できます。

次は、ミッションコントロールからエージェントセッションを[監視して操作][next-lesson]します。

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills

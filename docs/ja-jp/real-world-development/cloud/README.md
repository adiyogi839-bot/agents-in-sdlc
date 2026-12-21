---
slug: ja-jp/real-world-development/cloud
title: "GitHub Copilotクラウドエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilotクラウドエージェント](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)**は、GitHub Copilotがクラウド上で非同期に作業できるようにします。GitHubで作業を割り当てると、クラウドエージェントがバックグラウンドでリポジトリを調査し、変更を加えてプルリクエストを作成します。その間、別の作業に集中できます。

これらの演習では、クラウドエージェントが従うカスタム指示を追加し、GitHub Issueを割り当てて作業を実装させます。プルリクエストを確認し、カスタムエージェントを使用して作業方法を調整し、エージェントダッシュボードからセッションを監視・操作した後、プルリクエストを確認して結果を反復改善します。

## 演習

| 演習 | トピック | 説明 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリとcodespaceを作成する |
| [1. カスタム指示][ex1] | コンテキスト | クラウドエージェントが従うカスタム指示を追加する |
| [2. クラウドエージェント][ex2] | 非同期エージェント | CopilotクラウドエージェントにIssueを割り当てる |
| [3. カスタムエージェント][ex3] | 専門エージェント | カスタムエージェントを確認して使用する |
| [4. エージェントの管理][ex4] | 監視 | エージェントセッションを監視して操作する |
| [5. 結果の反復改善][ex5] | 確認 | プルリクエストを確認し、Copilotの作業を反復改善して次のステップを選択する |

## 前提条件

ワークショップに参加する前に、次の準備が必要です。

- [ ] 有効な**Copilot Student、Pro、Pro+、Business、またはEnterprise**プランが設定されたGitHubアカウント
- [ ] アカウントまたは組織でクラウドエージェントが有効になっていること

> [!TIP]
> 有料プランをお持ちでない場合は、確認済みの学生は[GitHub Education][callout-student-plan-education]を通じてGitHub Copilotを無料で利用できます。**Copilot Student**プランには、このワークショップで使用するエージェント、MCP、コードレビュー、Copilot CLIの機能が含まれます。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> クラウドエージェントは、**Copilot Student、Pro、Pro+、Business、Enterprise**で利用できます。Copilot Freeを除くすべてのプランで利用可能です。Copilot BusinessまたはEnterpriseでは、管理者が組織でクラウドエージェントを有効にする必要があります。

> [!NOTE]
> このハーネスではMCPを使用しません。CopilotでMCPサーバーを使用する方法については、[CLIハーネス](../cli/)または[VS Codeハーネス](../vscode/)を参照してください。

## はじめに

**[演習0：前提条件から開始する →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/

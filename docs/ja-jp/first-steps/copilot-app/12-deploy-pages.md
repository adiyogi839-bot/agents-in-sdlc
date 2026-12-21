---
title: "レッスン 12 - GitHub Pagesでサイトをデプロイする"
description: "GitHub Copilotアプリを使用してPagesワークフローを設定し、プルリクエストを確認して、公開されたSpace Quizを検証します。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

GitHub Pagesを使用してSpace Quizを公開し、誰でも利用できるようにします。Copilotはワークフローの準備とデプロイの案内ができますが、変更を確認し、サイトが公開されていることを確認する責任はユーザーにあります。

このレッスンでは、次のことを行います。

- CopilotにGitHub Pagesのデプロイ設定を依頼する。
- マージ前にワークフローとプルリクエストを確認する。
- デプロイを確認し、公開されたサイトを検証する。

## シナリオ

Space QuizはすべてGitHubリポジトリにありますが、利用者が簡単に試せる方法が必要です。GitHub Pagesを使用して単一ファイルのサイトを公開すると、サーバーやランタイム依存関係を追加せずに、公開URLから利用できるようになります。

## Copilotにデプロイを準備してもらう

> [!WARNING]
> プルリクエストの作成はコードをコミットしてプッシュする可能性があります。このプロンプトを送信する前に、承認設定と対象リポジトリを確認してください。**Approve all**を選択している場合は、別途確認プロンプトが表示されるとは限りません。

Copilotアプリの`space-quiz`セッションで、次のプロンプトを送信します。

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## ワークフローとプルリクエストを確認する

1. リポジトリにREADMEがまだない場合のみREADMEが追加されることを確認します。
2. ワークフローのビルド、デプロイ手順、トリガー、権限など、プルリクエストの変更を確認します。
3. マージされていないプルリクエストではなく、デフォルトブランチからワークフローがデプロイされることを確認します。
4. 必要な修正を依頼し、更新された差分を確認します。マージを承認する前に、必要なプルリクエストチェックがすべて完了するまで待ちます。

## マージとデプロイを承認する

> [!WARNING]
> 次のプロンプトは、エージェントに確認済みのプルリクエストのマージ、リポジトリのPages設定の変更、サイトの公開を承認します。確認とプルリクエストを確認した後にのみ送信してください。承認設定によっては、追加の確認プロンプトなしでこれらの操作が実行される場合があります。

確認したプルリクエストの番号で`<PR_NUMBER>`を置き換えて、このプロンプトを個別に送信します。

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![マージされたSpace Quizのプルリクエスト、Build website、Upload artifact、Deploy to Pagesの手順を含む成功したGitHub ActionsのDeploy website実行、および公開されたSpace Quiz（yourname.github.io/space-quiz/）を示す3段階の図。](../../../_images/first-steps-app-pages-deploy.svg)

## デプロイを検証する

1. GitHub Actionsのデプロイ実行が成功するまで確認します。
2. 報告されたURLを開き、Space Quizが読み込まれることを確認します。

エージェントがPagesを有効にできない場合、またはマージできない場合は、提示された具体的な手順に従います。デプロイが成功し、公開されたサイトが読み込まれるまでタスクは完了したものとして扱わないでください。

## まとめと次のステップ

Space Quizが公開サイトとして利用できるようになり、エージェントの報告だけに頼らずデプロイを検証しました。[レッスン13：確認と次のステップ][next-lesson]に進みます。

[next-lesson]: ../13-review/

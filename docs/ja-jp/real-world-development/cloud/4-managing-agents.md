---
title: "演習4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

クラウドエージェントは非同期かつ自律的に動作しますが、タスクを監視できることも重要です。GitHub.comの[エージェントページ][agents-page]をミッションコントロールとして使用すると、オープンなプルリクエストを持つすべてのエージェントタスクを確認し、実行中のセッションを操作できます。

このレッスンでは、次の作業を行います。

- エージェントページを確認してクラウドエージェントのタスクを監視する。
- 実行中のセッションを操作して追加機能を依頼する。

## シナリオ

ハイコントラストモードを作成するエージェントに対し、チームはライトモードも追加したいと判断しました。スタイルと切り替え機能を更新している作業の中にライトモードを含めるのが自然です。

## Copilotクラウドエージェントのタスクを確認する

1. [Copilotエージェントページ](https://github.com/copilot/agents)に移動します。
2. 割り当てたタスクを確認します。
3. 実行中のタスクを選択し、Copilotが行った操作、リポジトリのチェックアウト、環境の作成、MCPサーバーのセットアップなどを確認します。
4. 右側のプルリクエストペインで、変更されたファイルを確認します。

> [!NOTE]
> 表示される手順はCopilotの作業状況や採用した方法によって異なります。

## クラウドエージェントを操作する

ハイコントラストモードに加えてライトモードも追加するよう依頼します。

1. ハイコントラストモードに関するセッションを選択します。

   ![ミッションコントロールのアクセシビリティセッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了して作業を開始するまで数分間セッションを確認します。
3. **Steer active session while Copilot is working**ダイアログに次のプロンプトを追加します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![クラウドエージェントのタスクとセッション操作ダイアログを示すスクリーンショット](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd>キーを押してプロンプトを送信します。
5. Copilotがプロンプトを認識し、作業内容に反映することを確認します。

## まとめと次のステップ

エージェントページをミッションコントロールとして使用し、タスクの監視と実行中セッションの操作方法を確認しました。次は、Copilotが作成したプルリクエストを反復改善します。[次のレッスン][next-lesson]に進んでください。

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview

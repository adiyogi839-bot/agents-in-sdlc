---
title: "演習0：前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Codeの演習を始める前に、環境を準備します。Tailspin Toysリポジトリのコピーを作成し、作業用の[codespace][codespaces]を起動して、エディターでGitHub Copilot Chatが利用できることを確認します。

## ラボリポジトリをセットアップする

[テンプレート][template-repository]からリポジトリのインスタンスを作成します。新しいリポジトリにはラボに必要なファイルが含まれます。

1. 新しいブラウザーウィンドウで[Tailspin Toysテンプレート][tailspin-template]を開きます。
2. **Use this template**ボタンを選択し、リポジトリのコピーを作成します。次に**Create a new repository**を選択します。

   ![Use this templateボタン](../../../_images/ex0-use-template.png)

3. イベント主催者の手順に従うか、GitHub Copilotにアクセスできる組織にリポジトリを作成します。

   ![リポジトリテンプレート設定](../../../_images/ex0-repository-settings.png)

4. 作成したリポジトリパスをメモします。

> [!NOTE]
> テンプレートからリポジトリを作成すると、GitHub Issueのバックログが自動的に作成されます。ワークショップではこのIssueを使用します。

## codespaceを作成する

[GitHub Codespaces][codespaces]を使用すると、ブラウザーからコードを作成、実行、デバッグできます。

1. 新しく作成したリポジトリを開きます。
2. 緑色の**Code**ボタンを選択します。
3. **Codespaces**タブから**+**ボタンを選択して新しいcodespaceを作成します。

   ![新しいcodespaceを作成する](../../../_images/ex0-create-codespace.png)

> [!CAUTION]
> 後の演習でこのcodespaceに戻るため、ブラウザーのタブで開いたままにしてください。

## GitHub Copilot Chatとエージェントモードを使用する

GitHub Copilot Chat拡張機能をインストールし、GitHubアカウントで認証します。codespaceでは拡張機能がインストール済みの場合があります。

1. codespaceに戻ります。
2. エディターの右側にCopilot Chatが表示されていない場合は、上部の**Copilot Chat**アイコンを選択します。
3. メッセージ欄に「Hello world」と入力して送信します。
4. 未認証の場合はGitHubアカウントへのサインインを求められるため、手順に従います。

   ![Copilot Chat認証プロンプト](../../../_images/ex1-copilot-authentication.png)

## まとめ

ラボリポジトリのコピーとcodespaceを作成し、Copilot Chatを使える状態にしました。

## 次のステップ

[演習1 - カスタム指示][next-lesson]で、プロジェクトの規約をCopilotに教えます。

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces]: https://github.com/features/codespaces
[next-lesson]: ../1-custom-instructions/

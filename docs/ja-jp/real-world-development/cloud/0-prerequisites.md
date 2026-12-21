---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Copilotクラウドエージェントの演習を始める前に、環境を準備する必要があります。Tailspin Toysリポジトリのコピーを作成し、指示ファイルを編集してクラウドエージェントが生成した作業を確認する[codespace][codespaces]を起動します。

## ラボリポジトリをセットアップする

作成するコード用のリポジトリのコピーを作成するには、[テンプレート][template-repository]からインスタンスを作成します。新しいインスタンスにはラボに必要なファイルがすべて含まれ、演習を進める際に使用します。

1. 新しいブラウザーウィンドウで[Tailspin Toysテンプレート][tailspin-template]を開きます。
2. ラボリポジトリのページで**このテンプレートを使用**ボタンを選択し、自分用のリポジトリのコピーを作成します。次に**新しいリポジトリを作成**を選択します。

    ![このテンプレートを使用ボタン](../../../_images/ex0-use-template.png)

3. GitHubまたはMicrosoftが主催するイベントの一環としてワークショップを受講している場合は、メンターから提供された手順に従います。それ以外の場合は、GitHub Copilotにアクセスできる組織にリポジトリを作成できます。

    ![リポジトリテンプレート設定の入力画面](../../../_images/ex0-repository-settings.png)

4. 作成したリポジトリパス（**organization-or-user-name/repository-name**）をメモします。ラボの後半で参照します。

## codespaceを作成する

次にcodespaceを使用してラボ演習を進めます。

[GitHub Codespaces][codespaces]は、ブラウザーからコードの作成、実行、デバッグを行えるクラウド型の開発環境です。複数のプログラミング言語、拡張機能、ツールをサポートする完全なIDEを提供します。

1. 新しく作成したリポジトリに移動します。
2. 緑色の**Code**ボタンを選択します。

    ![Codeボタンを選択する](../../../_images/ex0-code-button.png)

3. **Codespaces**タブを選択し、**+**ボタンで新しいCodespaceを作成します。

    ![新しいcodespaceを作成する](../../../_images/ex0-create-codespace.png)

codespaceの作成には数分かかる場合がありますが、手動で各サービスをインストールする場合よりもずっと速く完了します。その間に、次の演習で取り上げるGitHub Copilotのその他の機能を確認できます。

> [!CAUTION]
> 後の演習でこのcodespaceに戻ります。今はブラウザーのタブで開いたままにしてください。

> [!NOTE]
> このワークショップはcodespaceまたはローカル[dev container][dev-containers]で実行できます。どちらの環境にもスムーズに進めるために必要な前提ソフトウェアがインストールされています。ローカルで実行する場合は、クローンしたリポジトリをVS Codeで開き、プロンプトが表示されたら**コンテナーで再度開く**を選択します。VS Codeがcodespaceと同じdev containerを構築します。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## まとめ

ラボリポジトリのコピーを作成し、Copilotクラウドエージェントと作業するためのcodespaceの作成も開始しました。

## 次のステップ

クラウドエージェントが従うカスタム指示を追加します。[演習1 - カスタム指示][next-lesson]に進んでください。

## リソース

- [GitHub Codespacesの概要][codespaces]
- [テンプレートからリポジトリを作成する][template-repository]
- [Codespacesの概要][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/

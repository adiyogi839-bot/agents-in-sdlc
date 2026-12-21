---
title: "演習1 - カスタム指示（クラウドエージェント）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン：前提条件][previous-lesson] · [次のレッスン：Copilotクラウドエージェント →][next-lesson]

生成AIで作業する際はコンテキストが重要です。タスクを特定の方法で実行する必要がある場合や、Copilotが知るべき背景情報がある場合は、そのコンテキストにCopilotがアクセスできるようにする必要があります。[指示ファイル][instruction-files]を使用すると、Copilotに何をしてほしいかだけでなく、どのように行うかも伝えられます。

この演習では、次の作業を行います。

- リポジトリのカスタム指示とパススコープの指示ファイルを通して、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準がCopilotに届く仕組みを確認する。
- `.github/copilot-instructions.md`にリポジトリ全体の新しい標準を追加する。

> [!NOTE]
> VS CodeハーネスやCLIハーネスとは異なり、この演習ではbefore/after形式のプロンプトは使用しません。CopilotクラウドエージェントはGitHub Issue上で非同期に作業するため、リアルタイムの並べて比較は難しいためです。このハーネスの後半で、クラウドエージェントが生成するプルリクエストを確認するときに、指示ファイルが与える影響を確認できます。

## 指示ファイル

Tailspin Toysには、開発手法に関するガイドラインと要件があります。

- データ層では常に単体テストを作成します。
- UIはダークモードを採用し、モダンな外観にします。
- コードにはTSDocドキュメントコメントを追加します。
- 各ファイルの先頭には、ファイルの目的を説明するコメントブロックを追加します。

指示ファイルを使用して、これらの実践に沿った作業をCopilotが行えるようにします。

カスタム指示には、リポジトリ全体の指示とタスクレベルの指示があります。

- `.github/copilot-instructions.md`はリポジトリへの**すべて**のリクエストに送られる単一の指示ファイルです。プロジェクトレベルの情報、使用する技術スタック、構築中の内容、ベストプラクティス、グローバルなガイダンスを記載します。
- `.github/instructions/*.instructions.md`は、特定のタスクやファイルタイプ向けの指示ファイルです。TypeScriptやAstroなどの言語固有のガイドライン、UIコンポーネントの作成、単体テストの作成などに使用できます。

> [!NOTE]
> Copilot Chatで指示ファイルを使用する場合、コード生成にのみ適用されます。コード補完や次の編集候補には適用されません。

## プロジェクトのカスタム指示を確認する

1. `.github/copilot-instructions.md`を開きます。
2. プロジェクトの概要と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure**などのセクションを確認します。
3. `.github/instructions`フォルダーを開き、Astro、Drizzle、テストなどの指示ファイルを確認します。
4. `.github/instructions/unit-tests.instructions.md`を開き、先頭の`applyTo`フィールドを確認します。このフィールドは指示を適用するファイルを決定します。
5. `.github/instructions/drizzle.instructions.md`を開き、下部の関連指示ファイルやプロジェクト内ファイルへのリンクを確認します。

## リポジトリ標準を追加する

次に、TSDocドキュメントコメントとファイルレベルのコメントヘッダーをコードに記載することをCopilotに指示します。

1. ターミナルでブランチを作成します。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. `.github/copilot-instructions.md`を開きます。
3. **Code formatting requirements**セクションを確認し、次のMarkdownを既存の標準の直下に追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. ファイルを保存します。

## 指示の更新をコミット、プッシュ、マージする

クラウドエージェントはIssueの対象ブランチから指示を読み取ります。変更を`main`に反映させる必要があります。

1. ファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. GitHubで`custom-instructions-cloud`から`main`へのプルリクエストを作成してマージします。

## まとめと次のステップ

指示ファイルからCopilotがコンテキストを取得する仕組みを確認し、リポジトリ全体のドキュメント標準を追加しました。次に、最初のIssueをCopilotクラウドエージェントに割り当てます。[次のレッスン][next-lesson]に進んでください。

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses

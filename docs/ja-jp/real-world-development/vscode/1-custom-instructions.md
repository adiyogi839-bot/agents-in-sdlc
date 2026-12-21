---
title: "演習1 - カスタム指示"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[前のレッスン：前提条件][previous-lesson] | [次のレッスン：エージェントモード][next-lesson]

## カスタム指示を確認する

リポジトリの`.github/copilot-instructions.md`と`.github/instructions/*.instructions.md`を開き、プロジェクト固有のコンテキスト、コーディング規約、ドキュメント標準を確認します。

> [!NOTE]
> 指示ファイルはコード補完ではなくCopilot Chatのコード生成に使用されます。

## リポジトリ標準を追加する

1. `.github/copilot-instructions.md`の**Code formatting requirements**セクションを開きます。
2. エクスポートした関数にTSDocコメントを追加し、ファイルの先頭に目的を説明するコメントブロックを追加するというルールを記載します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

3. ファイルを保存し、変更をコミットします。

## まとめ

カスタム指示を追加し、Copilotがリポジトリの規約に従う準備を整えました。

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/

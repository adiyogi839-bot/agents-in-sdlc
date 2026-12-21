---
title: "演習4 - カスタム指示でCopilotをガイドする"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

リポジトリの指示ファイルを確認し、フィルター機能の実装に使用できる規約を追加します。

1. `.github/copilot-instructions.md`を開きます。
2. プロジェクトの構造、コード規約、テスト要件を確認します。
3. 必要なドキュメントコメントやファイルヘッダーの規約を追加します。
4. Copilot CLIのフィルター機能の作業にその指示を適用します。

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/

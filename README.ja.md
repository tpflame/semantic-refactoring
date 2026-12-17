# Semantic Refactoring

[English README](README.md) · [設計思想](PHILOSOPHY.ja.md) · [English Philosophy](PHILOSOPHY.md)

既存コードから言語非依存の意味仕様を抽出し、必要なモジュールだけを再設計するエージェントスキルです。通常の修正も妨げず、将来の言語移行・環境移行・一般公開に備えます。

**意図された振る舞いを継承し、実装の偶発的な複雑性は継承しない。**

## 導入

Codex の場合、本リポジトリをプロジェクトの `.agents/skills/semantic-refactoring` に配置します。他の Agent Skills 対応エージェントでは各環境のスキル配置手順に従ってください。既定のスキルは英語版です。

```sh
git clone https://github.com/tpflame/semantic-refactoring.git .agents/skills/semantic-refactoring
```

## 使用例

- PATCH: 軽微な修正と意味的差分の確認
- REFACTOR: 外部契約を維持した構造改善
- EXTRACT: コードを変更せず仕様を抽出
- REBUILD: 仕様とテストを基に再構築
- MIGRATE: 言語・実行環境の移行

例：「semantic-refactoring スキルを使い、集計モジュールを MIGRATE モードで Python から Rust に移行してください。既存APIを維持し、新旧比較テストを実行してください。」

- [スキル（日本語）](SKILL.ja.md)
- [意味仕様テンプレート（日本語）](assets/MODULE.template.ja.md)
- [移行ガイド（日本語）](references/migration.ja.md)
- [設計思想](PHILOSOPHY.ja.md)

## 開発状況

v0.1.0 — experimental. 実際のエージェントによる比較実験、性能・トークン消費の測定は未実施です。テスト合格は完全な意味的同等性の証明ではありません。

## ライセンス

リポジトリに LICENSE ファイルがある場合は、その条件に従ってください。公開されているだけでは改変・再配布の許諾を意味しません。

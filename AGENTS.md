# AGENTS.md

このリポジトリは `sketch-brick`（プレフィックス `sb-`）の AI エージェントスキル集です。変更時は以下の構成・規約・境界に従ってください。

## プロジェクト概要と構成
- **目的**: ライトな仕様書駆動で AI エージェントを運用する 5 スキルセット（`plugin.json` 管理の `sketch-brick` プラグイン、v1.0.0）。ビルド対象コードはなく、Markdown とテンプレート資産で構成される。
- **ディレクトリ構成**:
  - `plugin.json`: プラグインメタデータ（名称・バージョン・リポジトリ情報）。
  - `README.md`: リポジトリ全体の概要・スキル一覧・使い方（日本語）。
  - `skills/<skill-name>/`: 各スキルの独立ディレクトリ（`sb-setup`、`sb-spec`、`sb-tdd`、`sb-e2e`、`sb-review-gate`）。
    - `SKILL.md`: スキル本体（必須、英語・YAML フロントマター + 手順）。
    - `README.md`: 人間向けの日本語概要・使い方。
    - `references/`: オンデマンド参照用の詳細ガイド・例。
    - `assets/templates/`: `skills/sb-setup/` 配下の静的テンプレート・ルール雛形。

## スキル作成・編集規約
- **ディレクトリと命名**: ディレクトリ名と `SKILL.md` フロントマターの `name` を一致させ、`sb-` プレフィックス付きの kebab-case（小文字英数字とハイフン、64 文字以内）にする。
- **フロントマター**: `name` と `description` を定義し、`description` に発動条件（`Use when ...` 等）と非発動境界（`Do not use for ...` 等）を簡潔に明記する。
- **段階的開示**: `SKILL.md` 本体は 500 行未満に収め、長い詳細やテンプレートは `references/`・`assets/` へ分離して 1 階層で直接リンクする（孤立ファイルを作らない）。
- **言語とパス**: `SKILL.md` と `references/` は原則英語（既存の日本語リファレンスは既存規約を維持）、`README.md` は日本語で記述する。パス区切りは `/` を使い、端末固有のローカル絶対パスを含めない。
- **ツール非依存性**: 特定エージェント固有のコマンド・設定ディレクトリ・独自フロントマターをスキル本文に埋め込まない。
- **相互参照の一貫性**: スキル間で他スキルを参照する際は `sb-setup` / `sb-spec` / `sb-tdd` / `sb-e2e` / `sb-review-gate` の名称と `tiohsa/sketch-brick` を統一して使用する。

## 検証・コマンド
- ビルド設定（`package.json`、`Makefile`、`pyproject.toml`）や CI ワークフローは未構成。
- `plugin.json` の構文検証:
  - `python3 -m json.tool plugin.json`
- `skillevaluator` 導入環境での静的検証:
  - `skillevaluator tier1 --no-llm -r cli skills/<skill-name>`（`-r cli` 指定で `reports/` への出力を抑制）
  - フル実行時: `skillevaluator tier1 skills/<skill-name>`
- 手動確認項目:
  - フロントマターの `name` とディレクトリ名の一致、`SKILL.md` の 500 行未満制限
  - `README.md`・`references/`・`assets/` への相対リンク切れがないこと
  - スキル間のトリガー重複や旧スキル名の残存がないこと

## 保護ファイルと安全境界
- **コミットしない生成物・作業領域**: `.gitignore` 対象の `reports/`、`results/`、`evals/`、`.venv` 等。
- **機密情報の禁止**: API キー・トークン・個人情報（PII）・端末固有の絶対パスを含めない。
- **実行前に必ず確認する操作**:
  - 既存スキルの削除・リネーム、または `plugin.json` のバージョン・メタデータ変更
  - 破壊的なファイル操作・Git 操作
  - 外部ネットワークアクセスを伴う操作や `.gitignore` 対象ファイルの強制コミット

## PR・レビュー観点
- 5 スキル（Sketch: `sb-setup` / `sb-spec`、Brick: `sb-tdd` / `sb-e2e` / `sb-review-gate`）間で責務・トリガー条件が重複していないか
- `SKILL.md`・`README.md`・`references/`・`assets/templates/` のリンクと相互参照に不整合がないか
- ツール固有の前提・ローカルパス・機密情報が混入していないか

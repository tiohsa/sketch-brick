# sketch-brick (`sb-`)

ライトな仕様書駆動で AI エージェントを走らせるための 5 つのスキルセットです（`plugin.json` 管理、**v1.0.0** / 全 5 スキル、プレフィックス `sb-`）。

* **Sketch（上流）：** 分厚い設計書で縛らず、最小限のアーキテクチャ方針と仕様を素早く描く。
* **Brick（下流）：** TDD・E2E・レビューゲートを通し、確実に動くコードを積み上げる。

Open Agent Skills 仕様に準拠しており、OpenAI Codex、Anthropic Claude、Google Antigravity / Gemini CLI、GitHub Copilot などの環境で共通して利用できます。

## ディレクトリ構成

```text
.
├── plugin.json                 # プラグインメタデータ（名称・バージョン・リポジトリ情報）
├── README.md                   # リポジトリ全体の概要・スキル一覧（本書）
└── skills/
    └── <skill-name>/           # 各スキルの独立ディレクトリ（sb-* / kebab-case）
        ├── SKILL.md            # スキル本体（必須、英語・YAML フロントマター + 手順）
        ├── README.md           # 人間向けの日本語概要・使い方
        ├── references/         # 詳細ガイド・リファレンス（任意）
        └── assets/             # 静的テンプレートや設定雛形（任意）
```

## スキル一覧

### Sketch（上流：方針・仕様）

| スキル | 役割 | 定義 |
| :--- | :--- | :--- |
| [sb-setup](skills/sb-setup/README.md) | エージェントが迷わない構造・責務分割の方針策定 | [SKILL.md](skills/sb-setup/SKILL.md) |
| [sb-spec](skills/sb-spec/README.md) | 最小限かつ曖昧さのない仕様書（`SPEC.md` 等）の起草 | [SKILL.md](skills/sb-spec/SKILL.md) |

### Brick（下流：実装・検証・ゲート）

| スキル | 役割 | 定義 |
| :--- | :--- | :--- |
| [sb-tdd](skills/sb-tdd/README.md) | テスト先行で仕様をコードに落とし込む反復実装 | [SKILL.md](skills/sb-tdd/SKILL.md) |
| [sb-e2e](skills/sb-e2e/README.md) | ユーザー視点・結合レベルでの動作検証 | [SKILL.md](skills/sb-e2e/SKILL.md) |
| [sb-review-gate](skills/sb-review-gate/README.md) | マージ前の品質ゲート・レビュー基準のチェック | [SKILL.md](skills/sb-review-gate/SKILL.md) |

## 使い方・配置方法

利用したいスキルのディレクトリ（`skills/<skill-name>/`）を、プロジェクトまたはユーザー環境のスキル配置先へコピーして利用します。

* **リポジトリ単位（チーム共有）**: `.agents/skills/<skill-name>/`
* **ユーザー単位（個人共通）**: `~/.agents/skills/<skill-name>/`

また、`gh skill` コマンドでリポジトリから直接インストールしたり、`plugin.json` を通じてプラグイン全体（`sketch-brick` v1.0.0）として利用することもできます。

```bash
# 認識されるスキルの確認（プレビュー）
gh skill preview tiohsa/sketch-brick

# 個別スキルのインストール例
gh skill install tiohsa/sketch-brick sb-setup
```

各スキルの具体的なプロンプト例や入出力仕様は、上記一覧の個別 `README.md` を参照してください。

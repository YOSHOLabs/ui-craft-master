# ui-craft-master

An independent, original Progressive Disclosure UI/UX design, motion, iconography, CTA copywriting, frontend security, and accessibility audit skill for Antigravity and AI coding agents.

Antigravity および AI コーディングエージェント向けの、独立作成した UI/UX 設計・演出・コピー・セキュリティ・アクセシビリティ監査スキルです。段階的開示（Progressive Disclosure）構成により、必要なリファレンスだけを読み込んでコンテキスト消費を抑えます。

## Inspired by (Open-Source Guidelines)

設計ワークフロー・監査基準の考え方については、以下のオープンソースプロジェクトから着想を得ています（詳細は [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) を参照）。

- `frontend-design` (Apache-2.0) — 2 パス設計、独自性のある視覚設計、タイポグラフィ、UI ライティング
- `impeccable` (Apache-2.0) — 4 つの Surface Mode（`Persuade` / `Operate` / `Read` / `Experience`）、Craft Floor、レイアウト・コピー改善
- `web-design-guidelines` (`vercel-labs/web-interface-guidelines`) — アクセシビリティ、フォーム、モーション、パフォーマンス、i18n、`file:line` 監査フォーマット

## Recommended Design Resources (参考デザインサイト)

UI/UX の実例やアセットを探す際の外部参考サイト一覧です。  
*(※ 本リポジトリにはこれらのサイトの画像・アイコン・テンプレート・本文・プロンプト等の素材やデータは一切含まれておらず、各サイトとの提携・推奨関係もありません。)*

| # | サイト | 特徴・カテゴリ |
|---|---|---|
| 1 | `godly.website` | モダン Web デザイン・タイポグラフィ・演出ギャラリー |
| 2 | `neaticons.com` | 24×24px グリッドのベクターアイコン素材 |
| 3 | `shotreel.app` | スクリーンショット・UI モックアップの見せ方・動画化ツール |
| 4 | `motionin.design` | 物理ベース・カーソル連動モーションの参考集 |
| 5 | `modulify.ai` | モジュラー構成の Web サイト構築・テンプレート生成 |
| 6 | `wedoflow.com` | コンバージョンを意識したテンプレート・フロー参考 |
| 7 | `landdding.com` | ランディングページ（LP）構成ギャラリー |
| 8 | `wonderlist.design` | マルチページ／フルサイトの設計リソース |
| 9 | `theinternetdesigns.com` | 現代的な Web レイアウト・UI インスピレーション集 |
| 10 | `cta.gallery` | CTA セクション・ボタン文言のギャラリー |
| 11 | `modulify.ai/templates` | 業種別のレイアウト・テンプレート集 |

## ディレクトリ構成

```text
ui-craft-master/
├── SKILL.md                              # スキル本体（発動条件・Surface Mode・2パス設計・信頼境界・参照ルーター）
├── README.md                             # 本ドキュメント
├── LICENSE                               # MIT License
├── SECURITY.md                           # セキュリティポリシー・脆弱性報告窓口
├── THIRD_PARTY_NOTICES.md                # 帰属表記・商標に関する非提携通知
├── .gitignore
└── references/
    ├── visual-world-and-layout.md        # 世界観・タイポ・LP 11モジュール構成・CSS規律
    ├── motion-and-showcase.md            # 物理/カーソルモーション・スクショ演出11類型
    ├── icons-and-cta-copy.md             # 24pxアイコン設計・CTA構成・UXマイクロコピー
    └── quality-audit-checklist.md        # Craft Floor / a11y / フロントエンドセキュリティ監査表
```

## インストール方法 / Installation

### Windows (PowerShell)

**グローバル配置（全プロジェクト共通・推奨）**

```powershell
git clone https://github.com/YOSHOLabs/ui-craft-master.git "$HOME\.gemini\config\skills\ui-craft-master"
```

**ワークスペース配置（特定プロジェクトのみ）**

```powershell
git clone https://github.com/YOSHOLabs/ui-craft-master.git ".agents\skills\ui-craft-master"
```

### macOS / Linux (bash / zsh)

**Global (recommended)**

```bash
git clone https://github.com/YOSHOLabs/ui-craft-master.git "$HOME/.gemini/config/skills/ui-craft-master"
```

**Workspace only**

```bash
git clone https://github.com/YOSHOLabs/ui-craft-master.git ".agents/skills/ui-craft-master"
```

配置後、Antigravity は `SKILL.md` の YAML フロントマター（`name` / `description`）を自動検出し、UI 設計・実装・アニメーション・コピー改善・監査タスクで必要なリファレンスのみを読み込んで発動します。

## Security

This repository contains static Markdown instructions only (no executable code, telemetry, or runtime network fetches). For safe-usage rules and private vulnerability reporting, see [SECURITY.md](SECURITY.md).

## Attribution & Trademarks

For open-source inspirations and trademark non-affiliation notices regarding referenced design websites, see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## License

MIT License — see [LICENSE](LICENSE).

# ui-craft-master

A unified, Progressive Disclosure UI/UX design, motion, iconography, CTA copywriting, and accessibility audit skill for Antigravity and AI coding agents—combining proven web patterns from 11 curated design references with strict anti-cliché craft rules and Web Interface Guidelines.

Antigravity および AI コーディングエージェント向けの統合 UI/UX 設計・実装・監査スキルです。
既存 3 スキルの設計規律・品質基準と、11 の Web デザイン参考サイトから抽出した実践知見を、段階的開示（Progressive Disclosure）構成にまとめています。

## 統合元リソース

### 既存スキル（設計規律・品質基準）
- `frontend-design` — 2 パス設計、独自性のある視覚設計、タイポグラフィ、UI ライティング
- `impeccable` — 4 つの Surface Mode（`Persuade` / `Operate` / `Read` / `Experience`）、Craft Floor、レイアウト・コピー改善
- `web-design-guidelines` — アクセシビリティ、フォーム、モーション、パフォーマンス、i18n、`file:line` 監査フォーマット

### 参考 Web サイト（11 サイト）

| # | サイト | 統合した知見 |
|---|---|---|
| 1 | `godly.website` | 世界観類型、タイポグラフィ主導の構成、シネマティック／スクロール連動演出 |
| 2 | `neaticons.com` | 24×24px グリッド、1.5px 基準ストローク、7 スタイル体系から 1 系統統一 |
| 3 | `shotreel.app` | スクショ・UI モックアップの 11 種フレーミング類型とアスペクト比選定 |
| 4 | `motionin.design` | 物理ベース／カーソル連動インタラクションと省エネ・アクセシビリティ実装基準 |
| 5 | `modulify.ai` | モジュラーなセクション設計思想 |
| 6 | `wedoflow.com` | コンバージョン重視のテンプレート構造 |
| 7 | `landdding.com` | LP の 11 モジュール心理導線フロー |
| 8 | `wonderlist.design` | マルチページ／フルサイトの設計ブループリント一貫性 |
| 9 | `theinternetdesigns.com` | 現代的なレイアウト・視覚階層トレンド |
| 10 | `cta.gallery` | CTA の 5 分類×4 レイアウトと行動喚起動詞・摩擦低減マイクロコピー |
| 11 | `modulify.ai/templates` | 業種別のセクション組替パターン（SaaS / Agency / Portfolio / E-Commerce / App / Docs） |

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

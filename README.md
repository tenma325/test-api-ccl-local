# 🚀 Cosmic Rewards

Affiliate & Viewer Telemetry Platform for casino streamers.
Built with **Vite + React 19 + TypeScript + Retool-inspired CSS**.

## 概要

カジノ配信者向けのアフィリエイト＆ビューアーテレメトリープラットフォーム。
SHUFFLE.com のアフィリエイトプログラムと連携し、視聴者にキックバック還元・チケット抽選・景品交換を提供。

## 🏗️ アーキテクチャ

- **ルーティング**: 軽量ハッシュルーティング (`window.location.hash`)
- **公開/管理者分離**: `#/admin` 専用ルート + 復号バルドゲート認証
- **認証フロー**: Discord接続 → SHUFFLE ID入力 → アフィリエイト検証（PENDING → VERIFIED）
- **未検証時**: 全機能ロック（交換・抽選・スロット不可）

```
ブラウザアクセス
├── /                     → 一般プレイヤー向け公開サイト（10タブ）
└── /#/admin              → 復号バルド (cosmic2026) → 管理者コントロールパネル
```

## 🧭 タブ構成（10タブ）

| # | タブ名 | 内容 |
|---|--------|------|
| 01 | 特集カジノ | KICK配信ステーション + SHUFFLEバナー + Newsletter + FAQ |
| 02 | ウィークリーレース | Top 10 + 動的賞金プール配分 |
| 03 | ラッフル抽選 | マルチキャンペーン + チケット投入 + 動的当選確率 |
| 04 | ストリーム景品所 | カジノチップ6段階 + 段階割引 + 透明化バナー |
| 05 | VIPプラン | 4ティア + ツールチップ + キックバック率表示 |
| 06 | プレゼント抽選 | ワンクリック応募 |
| 07 | ボーナスハント | スロット追跡 |
| 08 | 履歴 | 月次掛け金台帳 + キックバック/交換履歴ログ |
| 09 | 友達紹介 | 紹介リンク + 報酬表 + 紹介者台帳 |

## 🎨 デザインシステム

- **パレット**: Obsidian Deep Void (`#0c0b0a`) / Champagne Paper (`#f3e8d2`) / Antique Gold / Sage Green (`#8cb399`)
- **タイポグラフィ**: JetBrains Mono（全サイト統一）+ Cormorant Garamond（見出し）
- **レイアウト**: 固定サイドバー（340px）+ 固定ヘッダー（120px）
- **品質**: `impeccable detect` Exit Code 0（指摘事項ゼロ）

## 🛒 ストア価格表

| チップ額 | 必要チケット | 割引率 | 割引枚数 |
|---------|------------|--------|---------|
| $10 | 🎫 50枚 | — | — |
| $20 | 🎫 100枚 | — | — |
| $30 | 🎫 190枚 | 5% OFF | 🎫 10枚 |
| $50 | 🎫 360枚 | 10% OFF | 🎫 40枚 |
| $75 | 🎫 680枚 | 15% OFF | 🎫 120枚 |
| $100 | 🎫 1280枚 | 20% OFF | 🎫 320枚 |

## 👑 VIP ティア

| ランク | 条件 | キックバック率 | 特典 |
|--------|------|-------------|------|
| Bronze | $0+ | 10% | — |
| Silver | $10,000+ | 20% | — |
| Gold | $25,000+ | 50% | Shuffle Rain |
| Cosmic | $50,000+ | 100% | Shuffle Rain |

## 🔐 認証

| 項目 | 値 |
|------|-----|
| 管理者パスコード | `cosmic2026` |
| 管理者URL | `http://localhost:5173/#/admin` |
| 一般公開URL | `http://localhost:5173/` |
| デフォルト言語 | 日本語 (ja) |

## 💻 技術スタック

| 項目 | 値 |
|------|-----|
| フロントエンド | React 19 + TypeScript 5.5 + Vite 8.0 |
| デザイン | Retool Fusion + JetBrains Mono |
| ビルド時間 | **119ms** |
| JS bundle | 319.54 kB (gzip: 90.71 kB) |
| CSS bundle | 16.64 kB (gzip: 3.89 kB) |

## 📂 プロジェクト構成

```
src/
├── App.tsx          (3,255行 — 単一ファイルSPA)
├── App.css          (1,019行 — Retool Fusion デザインシステム)
├── main.tsx         (エントリポイント)
└── index.css        (グローバルスタイル)
```

## 🚧 本番化ロードマップ

1. Supabase連携（`.env` + データベース永続化）
2. Discord OAuth2 本物認証（モック→実装）
3. SHUFFLE API 実データ同期スクリプト

---

詳細な開発ログは [docs/DEVLOG.md](docs/DEVLOG.md) を参照。

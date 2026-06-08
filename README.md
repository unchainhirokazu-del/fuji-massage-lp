# 富士マッサージサロン LP（ランディングページ）

静岡県富士市のマッサージサロン「富士」のランディングページです。

## プロジェクト概要

本来の自分へ戻るきっかけを届ける、高級感のあるマッサージサロンのランディングページ。

### 特徴

- **レスポンシブデザイン**：モバイル・タブレット・デスクトップ対応
- **高級感のあるUI/UX**：BIBIMAKE デザイン言語を採用
- **スクロールアニメーション**：IntersectionObserverを使った動的表示
- **完全なコンバージョン最適化**：複数のCTA（Call-to-Action）を配置
- **画像統合**：ヒーロー画像、施術ビフォーアフター、お客様の声など

## セクション構成

1. **ヘッダー**：トップリボン + 固定CTA
2. **ヒーロー**：実写統合画像
3. **CTA**：初回限定特別価格ボタン（アニメーション付き）
4. **チェックリスト**：7つのお悩み診断
5. **PROBLEM**：年齢のせいではない不調の原因
6. **SOLUTION**：当サロンのアプローチ（2段階画像）
7. **VOICE**：お客様の声（3人分のビフォーアフター）
8. **FEATURE**：当サロンが大切にしていること（3つの特徴）
9. **COMPARE**：普通のマッサージとの違い（比較表）
10. **STORY**：富士ストーリー（サロン創設のきっかけ）
11. **最終CTA**：初回予約ボタン
12. **固定フッターCTA**：スクロール位置に関わらずアクセス可能

## ファイル構成

```
17_fuji-massage-lp/
├── index.html                  メインLP（画像は外部参照・軽量）
├── assets/
│   └── images/
│       ├── hero/               hero-main / cta-hero-button
│       ├── sections/           checklist / problem / solution / feature / compare / story
│       └── voice/              voice-01〜03 のアバター + ビフォーアフター
├── docs/
│   └── ANALYTICS_SETUP.md      計測タグ（広告/解析/ヒートマップ）導入ガイド
├── vercel.json                 セキュリティヘッダー + CSP + キャッシュ設定
├── robots.txt                  クローラー制御
├── package.json
├── README.md
└── .gitignore
```

> 画像はすべて `assets/images/` に外部ファイルとして配置（セクション名でリネーム済み）。
> 以前のbase64埋め込み（2.2MB）からファイル分離し、index.html は約26KBに軽量化。

## デプロイ方法

### ① 今すぐ：Vercel直アップロード

フォルダーごと Vercel にドラッグ＆ドロップ（または `vercel` CLI）でデプロイ。
`vercel.json` のセキュリティヘッダーが自動適用される。

```bash
npx vercel        # プレビュー
npx vercel --prod # 本番
```

### ② 今後：GitHub連携 + 独自ドメイン

```bash
git init
git add .
git commit -m "Initial commit: fuji massage lp"
git remote add origin https://github.com/YOUR_USERNAME/fuji-massage-lp.git
git branch -M main
git push -u origin main
# → Vercelダッシュボードでリポジトリをインポート
# → Settings > Domains で独自ドメインを追加
# → robots.txt にサイトマップURLを追記
```

### ローカルでの確認

```bash
npm start   # または npx http-server
```

ブラウザで http://localhost:8080 を開いて確認してください。

## 計測タグ（広告ピクセル / アナリティクス / ヒートマップ）

導入手順とセキュリティ（CSP）の扱いは [docs/ANALYTICS_SETUP.md](docs/ANALYTICS_SETUP.md) を参照。
`index.html` 内の `TRACKING-HEAD` / `TRACKING-BODY` マーカー間にタグを貼り付ける。

## 技術スタック

- **HTML5**：セマンティックなマークアップ
- **CSS3**：フレックスボックス、グリッド、グラデーション、アニメーション
- **Vanilla JavaScript**：IntersectionObserver、イベントリスナー
- **画像形式**：外部JPEGファイル（`assets/images/`配下、ブラウザキャッシュ有効）

## ブラウザ互換性

- Chrome（最新）
- Safari（最新）
- Firefox（最新）
- Edge（最新）

## パフォーマンス

- HTML本体：約26KB（画像分離により軽量化）
- 画像：外部ファイル化 + 遅延読み込み（`loading="lazy"`）でファーストビュー高速化
- HERO画像は `fetchpriority="high"` で優先読み込み
- アニメーション：60fps対応

## カラーパレット

- **メインピンク**：#de4f7e
- **ダークピンク**：#c1345a
- **ネイビー**：#1a3a52
- **クリーム色**：#fff8eb
- **ゴールド**：#d4a574

## フォント

- **見出し**：Shippori Mincho（日本語明朝体）
- **英字**：Montserrat（モダンなサンセリフ）
- **本文**：システムフォント

## 更新履歴

- **v21**：最終版 - お客様アイコン個別化、VOICE画像統合完了
- **v1-v20**：段階的な改修・画像統合

## サポート

ご質問やご要望については、サロンまでお問い合わせください。

---

**Last Updated**: 2026年6月8日

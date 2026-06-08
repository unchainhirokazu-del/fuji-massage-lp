# 計測タグ導入ガイド（広告ピクセル / アナリティクス / ヒートマップ）

このLPは将来的に以下の計測ツールを導入する前提でセキュリティ設定済みです。

| ツール | 用途 | 設置場所 |
|--------|------|----------|
| Google Tag Manager (GTM) | タグの一元管理（推奨） | head + body |
| Google Analytics 4 (GA4) | アクセス解析・CV計測 | head（またはGTM経由） |
| Meta広告ピクセル | Facebook/Instagram広告のCV計測 | body末尾 |
| Microsoft Clarity / Hotjar | ヒートマップ・録画 | body末尾 |

## 設置場所

`index.html` 内に以下のマーカーコメントを用意しています。**この間にタグを貼り付けてください。**

- `<!-- ▼ TRACKING-HEAD-START -->` 〜 `<!-- ▲ TRACKING-HEAD-END -->`（`<head>`内）
  → GTM本体、GA4(gtag.js)
- `<!-- ▼ TRACKING-BODY-START -->` 〜 `<!-- ▲ TRACKING-BODY-END -->`（`</body>`直前）
  → GTMの`<noscript>`、Meta Pixel、Clarity、Hotjar

## セキュリティ（CSP）について

`vercel.json` の `Content-Security-Policy` で、**許可した送信先のみ**スクリプト実行・通信を認めています。
これにより、万一改ざんされても許可外ドメインへの情報送信をブラウザがブロックします。

現在許可済みのドメイン：
- Google: `googletagmanager.com` / `google-analytics.com` / `doubleclick.net`
- Meta: `connect.facebook.net` / `facebook.com`
- Clarity: `*.clarity.ms`
- Hotjar: `*.hotjar.com` / `*.hotjar.io` / `static.hotjar.com` / `script.hotjar.com`

### 別のツールを追加するとき

上記以外のツール（例：LINE Tag、Yahoo!広告、TikTok Pixel）を入れる場合は、
そのツールの**スクリプト配信ドメインと通信先ドメイン**を `vercel.json` の
`script-src` / `connect-src` / `img-src` / `frame-src` に追記する必要があります。
追記しないとCSPにブロックされて動きません。

> ⚠️ `'unsafe-inline'` は現状スクリプトで許可しています（既存のインラインJS/タグ貼り付けのため）。
> より厳格にするなら、将来的にGTM経由へ統一し nonce/hash 方式へ移行することを推奨します。

## プライバシー・法令対応（重要）

- 計測タグ導入時は**プライバシーポリシー**ページの設置が必須（個人情報・Cookie利用の明示）。
- Cookie同意（同意管理）が必要な場合は、同意取得後にタグを発火させる構成にする。
- Meta Pixel / GA4 はIPや行動データを扱うため、利用規約・各広告媒体のポリシー遵守のこと。

## 動作確認

- GA4: リアルタイムレポートでアクセスが計測されるか
- Meta Pixel: Chrome拡張「Meta Pixel Helper」で発火確認
- Clarity/Hotjar: 管理画面でセッションが記録されるか
- CSP: ブラウザDevToolsのConsoleに `Refused to load ...` が出ていないか
  （出たら該当ドメインを `vercel.json` のCSPに追加）

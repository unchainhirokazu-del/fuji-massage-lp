# 開発メモ（DEV_MEMO）

### [2026-06-08] デプロイ前のファイル階層整備・画像分離・セキュリティ設定

**課題**: デプロイ準備。単一の `index.html`（2.2MB）に画像15枚がbase64埋め込みされており、
キャッシュ不可・GitHub差分不可・管理困難。今後、広告ピクセル/アナリティクス/ヒートマップを
導入する前提でセキュリティを徹底したフォルダー構成にする必要があった。

**ユーザーとの対話で決まったこと**:
- 画像フォルダーは「セクション別サブフォルダ」を採用（フラット1階層は将来見づらいため棄却）
- 導入予定の計測ツール：Google系(GA4/GTM)・Meta広告ピクセル・ヒートマップ(Clarity/Hotjar)
  → この3系統に絞ってCSPの許可ドメインを設定
- 当面は Vercel 直アップロード、今後 GitHub連携 + 独自ドメイン

**最終的な解決策**:
1. base64画像15枚を `assets/images/{hero,sections,voice}/` へ抽出し、セクション+内容でリネーム
   （例: hero-main.jpg, voice-01-beforeafter.jpg, compare-table.jpg）
2. index.html の base64 を外部参照に置換 → 2.2MB → 約28KB に軽量化
3. 画像に loading="lazy" / decoding="async" 付与、HERO は fetchpriority="high"
4. vercel.json をモダンな静的配信構成に刷新。
   - 旧 `builds`/`routes`（全URLをindex.htmlへ流す設定）は外部画像配信を壊すため**除去**
   - セキュリティヘッダー追加：CSP / HSTS / Referrer-Policy / Permissions-Policy / X-Frame-Options / nosniff
   - CSPで Google・Meta・Clarity・Hotjar のドメインのみ許可
   - assets は immutable 1年キャッシュ、index.html は must-revalidate
5. index.html に計測タグ用マーカー（TRACKING-HEAD / TRACKING-BODY）を設置
6. robots.txt、docs/ANALYTICS_SETUP.md（導入手順+CSP拡張方法）を新規作成

**判断理由**:
- 画像分離はLP高速化（広告品質スコア・CV率）とGitHub運用の両面で必須
- CSPはホワイトリスト方式。改ざん時に許可外ドメインへの送信をブラウザがブロックできる
- 別ツール追加時は vercel.json のCSPにドメイン追記が必要、と docs に明記して将来の事故を防止

**影響範囲**: index.html / vercel.json / README.md（新規: assets/, docs/, robots.txt, DEV_MEMO.md）

**学び・教訓**:
- Vercelの旧 `routes: [{src:"/(.*)", dest:"index.html"}]` は静的アセットも全部index.htmlに流すため、
  画像を外部化した時点で破綻する。静的サイトは `headers` のみ使い routes は使わない。
- `'unsafe-inline'`(script)は既存インラインJS/タグ貼付のため現状許可。将来GTM統一+nonce化が理想。
- 計測タグ導入時はプライバシーポリシー設置とCookie同意の検討が必須（docsに記載）。

# fixpower-lp-ab

Fix Power 高圧電力 固定料金プラン LP（A/Bテスト用）

## ファイル構成
- `index.html` — LP-A（メイン版 / 最大20%コスト削減訴求）。Netlify のトップ表示。
- `lp-b.html` — LP-B（新電力強化版 / 市場連動型からの脱出訴求）。

## デプロイ
Netlify（GitHub `nuworks-intern/fixpower-lp-ab` 連携）で公開。

## メモ
- 各HTMLは自己完結型（CSS埋め込み・外部CDNフォントのみ、相対参照なし）。
- フォーム送信先は各HTML内 `<form>` の `data-endpoint` を差し替え（現状デモ動作）。
- GA4 / 広告計測タグは `</head>` 直前・`</body>` 直前に貼付。

# fixpower-lp-a

Fix Power 高圧電力 固定料金プラン LP（A：コスト削減・安定訴求版）

A/Bテストのうち **LP-A**。市場連動リスク訴求の **LP-B** は別リポジトリ [`nuworks-intern/fixpower-lp-b`](https://github.com/nuworks-intern/fixpower-lp-b)。

## ファイル構成
- `index.html` — LP-A（メイン版 / 最大20%コスト削減・安定訴求）。Netlify のトップ表示。

## デプロイ
Netlify（GitHub `nuworks-intern/fixpower-lp-a` 連携）で公開。

## メモ
- HTMLは自己完結型（CSS埋め込み・外部CDNフォントのみ、相対参照なし）。
- フォーム送信先は `<form>` の `data-endpoint` を差し替え（現状デモ動作）。
- GA4 / 広告計測タグは `</head>` 直前・`</body>` 直前に貼付。

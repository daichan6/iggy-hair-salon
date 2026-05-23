作成日: 2026-05-23 ○

# 美容室IGGY ／ POPコミックLPテンプレート

参考: https://promo.shonenjump.com/boukyaku/memorial-party/

## 使い方
1. このフォルダの `index.html` をブラウザで開く
2. 画像は `./漫画素材/` 配下を相対パスで参照しているため、フォルダごと配布すれば動作する

## 構成
- `index.html` … POPコミック版テンプレート（CSS/JS同梱・1ファイル完結）
- `案件メモ.md` … 設計判断・トンマナ・素材活用マップ
- `漫画素材/` … 集中線・吹き出し・オノマトペ・スタッフ写真など全素材

## カスタマイズポイント
- **配色**: `<style>` 内 `:root` のCSS変数を差し替えるだけでトーン総入れ替え可
- **コピー**: `.hero-title` / `.concept-title` / `.menu-item h4` 等を編集
- **スタッフ**: `.stylist-card` を増減（写真は `./漫画素材/オーナー素材/` を差し替え）
- **メニュー**: `.menu-item` を増減
- **アクセス**: `.map-wrap` に Google Maps の iframe を挿入

## 動作確認済の要素
- レスポンシブ（960px / 600px ブレイクポイント）
- セクションフェードイン（IntersectionObserver）
- マーキー（CSS animation）
- ナビゲーションのモバイルトグル

# 世界遺産訪問済チェッカー

ユネスコ世界遺産（2026年登録分まで、1,273件）の訪問記録をつけるチェックリストです。

公開ページ: https://nekomami-create.github.io/world-heritage/

- 地域別（日本は別枠）・種類別・国別に表示
- 行った遺産にチェック、訪問日は任意で記録
- 日本中心のイコールアース図法の世界地図で達成状況を表示
- 各遺産から Googleマップ（衛星写真）・日本語版Wikipedia・UNESCO へリンク
- 起動時におすすめの遺産を3行の紹介つきで表示

記録はブラウザの localStorage に保存されます。端末を移るときはページ下部の「バックアップと復元」を使ってください。

## データについて

- 遺産の一覧と座標: npm パッケージ `@worldwideview/wwv-plugin-unesco-sites` のデータ（UNESCO世界遺産リスト由来）
- 地図の海岸線: Natural Earth（`world-atlas` の land-110m）
- Wikipedia の記事名: Wikidata（ユネスコ遺産番号 P757 と日本語版の記事の対応）
- 日本語名と3行の紹介文: Claude による訳と作文です。正式な表記や事実と異なる場合があります

## ライセンス

MIT License（[LICENSE](LICENSE)）。自由に使ってかまいません。

ただし、次のデータは MIT の対象外で、それぞれの配布元の条件に従います。

- 遺産の一覧と座標: `@worldwideview/wwv-plugin-unesco-sites`（ISC）、元は UNESCO 世界遺産リスト
- 地図の海岸線: `world-atlas`（ISC）、元は Natural Earth

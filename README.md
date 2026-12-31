# モンキー配達

つるを渡り、荷物を投げ合って運ぶ2Dドット絵ゲーム。ボットと2〜5匹、ひとり、友達とオンライン（5人まで）の3モード。ステージはチュートリアル、初級、中級、上級と、3人・4人・5人専用コース。

- `index.html` ゲーム本体
- `supabase.js` 通信ライブラリ（@supabase/supabase-js 2.120.1）

オンラインは Supabase Realtime の Broadcast だけを使う。データベースには何も保存しない。
`index.html` の中のキーは公開用（publishable key）なので、見えて問題ない。

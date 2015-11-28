### <a name="negaposi"> ネガポジ判定
**エンドポイント**

210.140.71.3:8080/negaposi (POST)

**リクエストパラメータ**

|パラメータ|型|必須|デフォルト値|サンプル値|説明|
|---|---|---|---|---|---|
|url|string|o|-|http://anond.hatelabo.jp/touch/20151127105313,http://techlife.cookpad.com/entry/2015/11/27/194316|URL(カンマ区切り)|

**レスポンス(決定版)**

|フィールド|型|説明|
|---|---|---|
|pages|Array|ページの配列|
|pages/entry_id|string|エントリーID|
|pages/url|string|ページのURL|
|pages/bookmarks_num|int|ページのブックマークの数|
|pages/comments_num|int|ページの(空でない)コメント数|
|pages/nega_comments_num|int|ページのネガ寄りのコメント数|
|pages/posi_comments_num|int|ページのポジ寄りのコメント数|
|pages/nega_posi_words_num|int|ページのネガポジ言葉の数|
|pages/nega_words_num|int|ページのネガ言葉の数|
|pages/posi_words_num|int|ページのポジ言葉の数|
|pages/nega_words|Array|ページのネガ言葉の配列|
|pages/posi_words|Array|ページのポジ言葉の配列|
|pages/scores|Array|スコアの配列|
|pages/scores/sum|float|ポジ言葉の数 - ネガ言葉の数|
|pages/scores/average|float|(ポジ言葉の数 - ネガ言葉の数)/(ポジ言葉の数 + ネガ言葉の数)|
|pages/scores/posi_rate|float|ポジ言葉の数/(ポジ言葉の数 + ネガ言葉の数)|
|pages/scores/nega_rate|float|ネガ言葉の数/(ポジ言葉の数 + ネガ言葉の数)|

**レスポンス(簡略版)**

|フィールド|型|説明|
|---|---|---|
|pages|Array|ページの配列|
|pages/url|string|ページのURL|
|pages/score|float|ページ全体のネガポジ平均(-1.0〜+1.0)|
|pages/bookmarks_num|int|ページのブックマークの数|
|pages/comments_num|int|ページの(空でない)コメント数|
|pages/nega_comments_num|int|ページのネガ寄りのコメント数|
|pages/posi_comments_num|int|ページのポジ寄りのコメント数|
|pages/nega_words_num|int|ページのネガ言葉の数|
|pages/posi_words_num|int|ページのポジ言葉の数|
|pages/nega_words|Array|ページのネガ言葉の配列|
|pages/posi_words|Array|ページのポジ言葉の配列|

**レスポンス(構造化・詳細版)**

|フィールド|型|説明|
|---|---|---|
|pages|Array|ページの配列|
|pages/url|string|ページのURL|
|pages/score|float|ページ全体のネガポジ平均(-1.0〜+1.0)|
|pages/bookmarks_num|int|ページのブックマークの数|
|pages/comments_num|int|ページの(空でない)コメント数|
|pages/nega_comments_num|int|ページのネガ寄りのコメント数|
|pages/posi_comments_num|int|ページのポジ寄りのコメント数|
|pages/nega_words_num|int|ページのネガ言葉の数|
|pages/posi_words_num|int|ページのポジ言葉の数|
|pages/bookmarks|Array|ブックマークの配列|
|pages/bookmarks/score|float|ブックマークのネガポジ平均(-1.0〜+1.0)|
|pages/bookmarks/comment|string|ブックマークのコメント|
|pages/bookmarks/timestamp|string|ブックマークの投稿日時|
|pages/bookmarks/user|string|ブックマークの投稿ユーザー|
|pages/bookmarks/tags|Array|ブックマークのタグの配列|
|pages/bookmarks/nega_words_num|int|ブックマークのネガ言葉の数|
|pages/bookmarks/posi_words_num|int|ブックマークのポジ言葉の数|
|pages/bookmarks/nega_words|Array|ブックマークのネガ言葉の配列|
|pages/bookmarks/posi_words|Array|ブックマークのポジ言葉の配列|


**リクエスト例**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X POST \
-d '{"url":"http://anond.hatelabo.jp/touch/20151127105313,http://techlife.cookpad.com/entry/2015/11/27/194316"}' \
"http://210.140.71.3:8080/negaposi"
```

---
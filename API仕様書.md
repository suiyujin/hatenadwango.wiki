### <a name="negaposi"> ネガポジ判定
**エンドポイント**

210.140.71.3:8080/negaposi (POST)

**リクエストパラメータ**

|パラメータ|型|必須|デフォルト値|サンプル値|説明|
|---|---|---|---|---|---|
|urls|Array|o|-|[http://anond.hatelabo.jp/touch/20151127105313, http://techlife.cookpad.com/entry/2015/11/27/194316]|URL(複数可)|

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
|pages/nega_posi_words|Array|ページのネガポジ言葉の配列|
|pages/nega_words|Array|ページのネガ言葉の配列|
|pages/posi_words|Array|ページのポジ言葉の配列|
|pages/scores|Array|スコアの配列|
|pages/scores/sum|int|ポジ言葉の数 - ネガ言葉の数|
|pages/scores/average|float|(ポジ言葉の数 - ネガ言葉の数) / (ポジ言葉の数 + ネガ言葉の数)|
|pages/scores/posi_rate|float|ポジ言葉の数/(ポジ言葉の数 + ネガ言葉の数)|
|pages/scores/nega_rate|float|ネガ言葉の数/(ポジ言葉の数 + ネガ言葉の数)|

**リクエスト例**
```shell
curl -v \
-H "Accept: application/json" \
-H "Content-type: application/json" \
-X POST \
-d '{"urls":["http://anond.hatelabo.jp/touch/20151127105313, http://techlife.cookpad.com/entry/2015/11/27/194316"]}' \
"http://210.140.71.3:8080/negaposi"
```

---
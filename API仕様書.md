### <a name="negaposi"> ネガポジ判定
**エンドポイント**

210.140.71.3:8080/negaposi (POST)

**リクエストパラメータ**

|パラメータ|型|必須|デフォルト値|サンプル値|説明|
|---|---|---|---|---|---|
|url|string|o|-|http://anond.hatelabo.jp/touch/20151127105313,http://techlife.cookpad.com/entry/2015/11/27/194316|URL(カンマ区切り)|

**レスポンス**

|フィールド|型|説明|
|---|---|---|
|pages|Array|ページの配列|
|pages/url|string|ページのURL|
|pages/nega_num|int|ページ全体のネガコメント数|
|pages/posi_num|int|ページ全体のポジコメント数|
|pages/score|float|ページのネガポジ平均(-1.0〜+1.0)|
|pages/bookmarks|Array|ブックマークの配列|
|pages/bookmarks/comment|string|ブックマークのコメント|
|pages/bookmarks/|string|ブックマークのコメント|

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
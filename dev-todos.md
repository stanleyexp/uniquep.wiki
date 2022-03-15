## todos

- 單元測試 (pytest)
- 網站 (django)
  - api 查詢uniqueness  point
  - api 建立uniqueness  point (上傳 `uniqueness point.csv`)

- 儲存trie結構 (postgres ltree)
  - test locally
  - [CockroachDB Free Tier](https://www.cockroachlabs.com) (it has NOT supported `ltree` yet 😞 )
- db schema
  - uniqueness point (columns as same as `uniqueness-point-ipa.csv`)
    - "正體字", "拼音", "uniqueness point index", "uniqueness point alphabet"
  - tree

- 部署到 Vercel 


## enhancement

trie -> radix tree \
postgres letter -> elastic search/Neo4j (?

## done
~~after pinyin2 ->  漢語拼音 聲調5 去除~~

~~find a uniqueness point (tone)~~

```
有聲調  -> [字母]+ 檢查有沒有數字
       -> 字母+[數字]
```
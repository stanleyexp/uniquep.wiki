## todos

- 網站 (django)
  - api 查詢uniqueness  point
  - api 建立uniqueness  point (上傳 `uniqueness point.csv`)
  - auth by GitHub organization to call api(建立uniqueness  point)

- 儲存trie結構 (postgres ltree)
  - test locally
  - [CockroachDB Free Tier](https://www.cockroachlabs.com) (it has NOT supported `ltree` yet 😞 )
- db schema
  - Table [uniqueness point] (columns as same as `uniqueness-point-ipa.csv`)
    - "正體字", "拼音", "uniqueness point index", "uniqueness point alphabet"
  - Table [trie]

- 部署到 Vercel
- 流程
  - 新增 uniqueness  point
    - uniquep產生`ipa.csv` -> 上傳到網站(後端處理資料並儲存到資料庫)
  - 查詢 uniqueness  point
    - 網站查詢 (後端到資料庫撈資料 using Postgres Full-text search + 分頁)
  
- 英文 單元測試 (pytest)

## enhancement

trie -> radix tree \
postgres letter -> elastic search/Neo4j (?

[elasticsearch-analysis-pinyin](https://github.com/medcl/elasticsearch-analysis-pinyin) \
[Phonetic_algorithm](https://en.wikipedia.org/wiki/Phonetic_algorithm) \
[implementing-phonetic-search-with-elasticsearch](https://spinscale.de/posts/2021-06-30-implementing-phonetic-search-with-elasticsearch.html)

## done
~~after pinyin2 ->  漢語拼音 聲調5 去除~~ \
~~法文 單元測試 (pytest)~~ \
~~find a uniqueness point (tone)~~

```
有聲調  -> [字母]+ 檢查有沒有數字
       -> 字母+[數字]
```
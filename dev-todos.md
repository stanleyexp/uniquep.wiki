## todos
- 英文 單元測試 (pytest)
- https://github.com/stanleyexp/uniquep/issues/2
- https://github.com/stanleyexp/uniquep/issues/10

## install dragonmapper
`poetry add git+https://github.com/stanleyexp/dragonmapper.git`

## update dragonmapper
`poetry update dragonmapper`

## sync fork repo
`git submodule update --remote`

## cherry pick commit from another repo
`git fetch [branch URL] [Branch to cherry-pick from] && git cherry-pick [commit ID]`


## enhancement
- uniquep gui
- eng_to_ipa 的轉換速度很慢...看情況fork 修正
- memory usage of processing `.csv`
  - https://pythonspeed.com/memory/
- trie -> radix tree
  - https://prefixy.github.io
- postgres letter -> elastic search/Neo4j (?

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
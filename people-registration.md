
# index 생성
PUT people

# 생성된 index 확인
GET _cat/indices

# document 추가	
```
DELETE people

PUT /people
 {
    "mappings" : {
      "properties" : {
        "modifiedDate" : {
          "type" : "date"
        },
        "personComments" : {
          "type" : "text",
          "fields" : {
            "keyword" : {
              "type" : "keyword",
              "ignore_above" : 256
            }
          }
        },
        "personEmail" : {
          "type" : "text",
          "fields" : {
            "keyword" : {
              "type" : "keyword",
              "ignore_above" : 256
            }
          }
        },
        "personNickname" : {
          "type" : "text",
          "fields" : {
            "keyword" : {
              "type" : "keyword",
              "ignore_above" : 256
            }
          }
        },
        "personSns" : {
          "type" : "text",
          "fields" : {
            "keyword" : {
              "type" : "keyword",
              "ignore_above" : 256
            }
          }
        },
        "personTags" : {
          "type" : "text",
          "fields" : {
            "keyword" : {
              "type" : "keyword",
              "ignore_above" : 256
            }
          }
        }
      }
    }
  }


POST /people/_doc/1
{
  "personEmail": "abc@gmail.com",
  "personNickname": "비빔밥",
  "personComments": "Once you have a cluster up and running, you’re ready to index some data. There are a variety of ingest options for Elasticsearch, but in the end they all do the same thing: put JSON documents into an Elasticsearch index.",
  "personTags": ["food", "elasticsearch"],
  "personSns": "abc@facebook.com",
  "modifiedDate": "2019-09-10T12:10:30Z"
}

POST /people/_doc/2
{
  "personEmail": "bcd@gmail.com",
  "personNickname": "paper",
  "personComments": "I didn't realize we had to write each answer on a new sheet of paper. The parcel had only been loosely wrapped, and the paper had come off. Have you got a scrap of paper I could write on? He rifled through the papers on the desk, but couldn't find the photographs. The leaflets will be printed on recycled paper. Elasticsearch",
  "personTags": ["paper", "elasticsearch"],
  "personSns": "bcd@facebook.com",
  "modifiedDate": "2019-09-11T12:10:30Z"
}
```

# 검색
```
- 화면 조회(본문검색 + 태그)
- query 항목의 "elasticsearch"는 검색어
GET people/_search
{
  "query": {
    "multi_match": {
      "query": "elasticsearch", 
      "fields": ["personComments","personTags"] 
    }
  }
}

- 아래는 참조
- 본문 검색
POST /people/_search
{
    "query": {
        "match_phrase" : {
            "personComments" : "have a cluster up and running"
        }
    }
}

- tag 검색
GET people/_search
{
  "query": {
    "match": {
      "personTags": "paper" 
    }
  }
}

- email 검색
GET people/_search
{
  "query": {
    "term": {
      "personEmail.keyword": "abc@gmail.com"
    }
  }
}
```

# like 검색
```
GET /people/_search
{
    "query": {
        "wildcard": {
            "personComments": {
                "value": "*lastic*"
            }
        }
    }
}
```	

# paging
```
# the following request gets hits 11 through 20
GET /bank/_search
{
  "query": { "match_all": {} },
  "sort": [
    { "account_number": "asc" }
  ],
  "from": 11,
  "size": 10
}
```
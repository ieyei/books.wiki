
# index 생성
PUT people

# 생성된 index 확인
GET _cat/indices

# document 추가	
```
DELETE people

PUT people

POST /people/_doc
{
  "email": "abc@google.com",	
  "name": "gildong",
  "tags": ["그림","글","편집"],
  "conts":  "ES는 검색 엔진으로서 다양한 검색 방법을 제공",
  "sns": ["kakao.com/abc", "facebook.com/abc"],
  "uid": 1,
  "modified-date": "2019/08/29"
}

POST /people/_doc
{
  "email": "def@google.com",	
  "name": "ho hong",
  "tags": ["그림","글"],
  "conts":  "it rains a lot today",
  "sns": ["kakao.com/def", "facebook.com/def"],
  "uid": 2,
  "modified-date": "2019/08/28"
}

POST /people/_doc
{
  "email": "kkk@google.com",	
  "name": "kk gildong",
  "tags": "출판",
  "conts":  "It's hot today",
  "sns": ["kakao.com/kkk", "facebook.com/kkk"],
  "uid": 3,
  "modified-date": "2019/08/27"
}
```

# 검색
```
GET /people/_search
{
  "query": { "match_all": {} },
  "sort": [
    { "uid": "desc" }
  ]
}

GET /people/_search
{
  "query": { "match": { "name": "ho" } }
}

GET /people/_search
{
  "query": { "match": { "tags": "편집" } }
}
```

# like 검색
```
GET /people/_search
{
    "query": {
        "wildcard": {
            "conts": {
                "value": "*rain*"
            }
        }
    }
}
```	
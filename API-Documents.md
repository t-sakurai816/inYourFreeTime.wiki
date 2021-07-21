# API Documents

stg, prd 共通です

## CREATE

**POST**

`https://URL-endpoint.com/{stg or prd}/create/`

### Header

`Content-Type: application/json`

### Body

ちなみに項目がなくてもエラーになりません。

```
{
  "userName" : "テスト次郎",
  "title" : "スイミング",
  "desc" : "川で泳ぐのが好きです",
  "age" : "28",
  "gender": "man"
}
```
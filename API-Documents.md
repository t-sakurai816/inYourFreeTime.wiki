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

## Read

### READ-all

DynamoDBに入っているすべてのデータを取り出します。

**GET**

`https://URL-endpoint.com/{stg or prd}/items/`

#### sample

```
[
	{
		"userName": "テスト花子",
		"createdAt": "20210721123022",
		"id": "6b4bfd40-ea1f-11eb-b124-bba2dabd19a1",
		"title": "キャンプ",
		"desc": "山へ行って寝泊まりする"
	},
	{
		"userName": "テスト太郎",
		"createdAt": "20210721122212",
		"id": "46de62f0-ea1e-11eb-ad70-97da840373f2",
		"gender": "man",
		"title": "キャンプ",
		"age": "25",
		"desc": "山へ行って寝泊まりする"
	},
	{
		"userName": "テスト次郎",
		"createdAt": "20210721124002",
		"id": "c4fed460-ea20-11eb-be41-89b6a9d17ab7",
		"gender": "man",
		"title": "スイミング",
		"age": "28",
		"desc": "川で泳ぐのが好きです"
	}
]
```

### READ-once

DynamoDBに入っているデータから`id`を指定してデータを取り出します。

**GET**

`https://URL-endpoint.com/{stg or prd}/item/:id`

#### sample

```
curl https://URL-endpoint.com/{stg or prd}/item/item/c4fed460-ea20-11eb-be41-89b6a9d17ab7
{"userName":"テスト次郎","createdAt":"20210721124002","id":"c4fed460-ea20-11eb-be41-89b6a9d17ab7","gender":"man","title":"スイミング","age":"28","desc":"川で泳ぐのが好きです"}⏎
```


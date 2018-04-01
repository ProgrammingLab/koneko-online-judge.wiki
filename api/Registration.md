# 目次
   * [新規ユーザー登録について](#新規ユーザー登録について)
   * [<g-emoji class="g-emoji" alias="lock" fallback-src="https://assets-cdn.github.com/images/icons/emoji/unicode/1f512.png">🔒</g-emoji>ホワイトリストを取得する](#ホワイトリストを取得する)
      * [リクエスト](#リクエスト)
      * [レスポンス](#レスポンス)
   * [<g-emoji class="g-emoji" alias="lock" fallback-src="https://assets-cdn.github.com/images/icons/emoji/unicode/1f512.png">🔒</g-emoji>ホワイトリストにメールアドレスを追加する](#ホワイトリストにメールアドレスを追加する)
      * [リクエスト](#リクエスト-1)
      * [レスポンス](#レスポンス-1)
   * [<g-emoji class="g-emoji" alias="lock" fallback-src="https://assets-cdn.github.com/images/icons/emoji/unicode/1f512.png">🔒</g-emoji>ホワイトリストからメールアドレスを削除する](#ホワイトリストからメールアドレスを削除する)
      * [リクエスト](#リクエスト-2)
      * [レスポンス](#レスポンス-2)
   * [メールアドレスを検証する](#メールアドレスを検証する)
      * [リクエスト](#リクエスト-3)
      * [レスポンス](#レスポンス-3)
   * [メールアドレス検証トークンを検証する](#メールアドレス検証トークンを検証する)
      * [リクエスト](#リクエスト-4)
      * [レスポンス](#レスポンス-4)
   * [ユーザー登録をする](#ユーザー登録をする)
      * [リクエスト](#リクエスト-5)
      * [レスポンス](#レスポンス-5)

# 新規ユーザー登録について
ユーザー登録は、管理者がホワイトリストに追加したメールアドレスを持っているユーザーのみ行うことができます。

# 🔒ホワイトリストを取得する

## リクエスト
    GET /white_emails

## レスポンス
```
200 OK
Content-Type: application/json
[
  {
    "id": 1,
    "createdAt": "2018-03-30T00:00:33+09:00",
    "updatedAt": "2018-03-30T00:00:33+09:00",
    "lifeTime": -1,
    "email": "hoge@example.com",
    "createdByID": 1,
    "createdBy": {
      "id": 1,
      "name": "admin",
      "displayName": "admin",
      "authority": 1
    }
  }
]
```

# 🔒ホワイトリストにメールアドレスを追加する

## リクエスト
```
POST /white_emails
Content-Type: application/json
{
  "email": "hoge@example.com"
}
```

## レスポンス
```
201 Created
Content-Type: application/json
{
  "id": 1,
  "createdAt": "2018-03-30T00:27:43.662513219+09:00",
  "updatedAt": "2018-03-30T00:27:43.662513219+09:00",
  "lifeTime": -1,
  "email": "hoge@example.com",
  "createdByID": 1,
  "createdBy": {
    "id": 1,
    "name": "admin",
    "displayName": "admin",
    "authority": 1
  }
}
```

# 🔒ホワイトリストからメールアドレスを削除する

## リクエスト
```
DELETE /white_emails/:id
```

## レスポンス
```
204 No Content
```

# メールアドレスを検証する
指定されたメールアドレスにユーザー登録用のリンクを送信します。

## リクエスト
```
POST /registrations
Content-Type: application/json
{
  "email": "hoge@example.com"
}
```

## レスポンス
```
204 No Content
```

# メールアドレス検証トークンを検証する

## リクエスト
```
GET /registrations/:token
```

## レスポンス
```
204 No Content
```

# ユーザー登録をする
`name` は3文字以上15文字以下で半角英数、'_'、'.'、'-'のみ使用可能です。`dislpayName` は2文字以上25文字以下である必要があります(ただし空白のみはNG)。パスワードは8文字以上72文字以下で少なくともアルファベットと数字が含まれている必要があります。

## リクエスト
```
PSOT /registrations/:token
Content-Type: application/json
{
  "name": "koneko",
  "displayName": "こねこ" ,
  "password": "password123"
}
```

## レスポンス
レスポンスに含まれる`token`はログイントークンです。

```
201 Created
Content-Type: application/json
{
  "user": {
    "id": 2,
    "name": "koneko",
    "displayName": "こねこ",
    "email": "hoge@example.com",
    "authority": 0
  },
  "token": "1234_BzrTPUtYrsY8FobzxM7ed5bo01zEA4jW"
}
```

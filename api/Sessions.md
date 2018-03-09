# セッション
## ログイン
### リクエスト
    POST /sessions/login
    Content-Type: application/json
    {
      "email": "hoge@example.com",
      "password": "hoge"
    }

### レスポンス

    201 Created
    Content-Type: application/json
    {
      "token": "1234_BzrTPUtYrsY8FobzxM7ed5bo01zEA4jW"
    }
## 🔒ログアウト
    DELETE /sessions/logout
    Authorization: Bearer (token)

### レスポンス

    204 No Content
# ~~新規ユーザー登録~~

adminによってホワイトリストに追加されたメールアドレスを持つユーザー以外は、登録することができない。

## 🔒 ~~ホワイトリストにメールアドレスを追加する~~

### リクエスト

    POST /whitelist
    Content-Type: application/json
    [
      {
        "email": "piyo@example.com"
      }
    ]

### レスポンス

    201 Created
    Content-Type: application/json
    [
      {
        "id": 1,
        "email": "hoge@example.com"
      },
      {
        "id": 2,
        "email": "piyo@example.com"
      }
    ]
## 🔒 ~~ホワイトリストからメールアドレスを削除する~~

`id`に指定したメールアドレスをホワイトリストから削除する
### リクエスト

    DELETE /whitelist/:id

### レスポンス

    204 No Content
## 🔒 ~~ホワイトリストを取得する~~

### リクエスト

    GET /whitelist

### レスポンス

    200 OK
    Content-Type: application/json
    [
      {
        "id": 1,
        "email": "hoge@example.com"
      },
      {
        "id": 2,
        "email": "piyo@example.com"
      }
    ]


## ~~メール検証~~

### リクエスト

    POST /verify
    Content-Type: application/json
    {
      "email": "hoge@example.com"
    }

### レスポンス

    204 No Content

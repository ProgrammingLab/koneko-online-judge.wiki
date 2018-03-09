# 目次
   * [ログイン](#ログイン)
      * [リクエスト](#リクエスト)
      * [レスポンス](#レスポンス)
   * [<g-emoji class="g-emoji" alias="lock" fallback-src="https://assets-cdn.github.com/images/icons/emoji/unicode/1f512.png">🔒</g-emoji>ログアウト](#ログアウト)
      * [レスポンス](#レスポンス-1)
   * [<del>新規ユーザー登録</del>](#新規ユーザー登録)
   * [<g-emoji class="g-emoji" alias="lock" fallback-src="https://assets-cdn.github.com/images/icons/emoji/unicode/1f512.png">🔒</g-emoji> <del>ホワイトリストにメールアドレスを追加する</del>](#-ホワイトリストにメールアドレスを追加する)
      * [リクエスト](#リクエスト-1)
      * [レスポンス](#レスポンス-2)
   * [<g-emoji class="g-emoji" alias="lock" fallback-src="https://assets-cdn.github.com/images/icons/emoji/unicode/1f512.png">🔒</g-emoji> <del>ホワイトリストからメールアドレスを削除する</del>](#-ホワイトリストからメールアドレスを削除する)
      * [リクエスト](#リクエスト-2)
      * [レスポンス](#レスポンス-3)
   * [<g-emoji class="g-emoji" alias="lock" fallback-src="https://assets-cdn.github.com/images/icons/emoji/unicode/1f512.png">🔒</g-emoji> <del>ホワイトリストを取得する</del>](#-ホワイトリストを取得する)
      * [リクエスト](#リクエスト-3)
      * [レスポンス](#レスポンス-4)
   * [<del>メール検証</del>](#メール検証)
      * [リクエスト](#リクエスト-4)
      * [レスポンス](#レスポンス-5)

# ログイン
## リクエスト
    POST /sessions/login
    Content-Type: application/json
    {
      "email": "hoge@example.com",
      "password": "hoge"
    }

## レスポンス

    201 Created
    Content-Type: application/json
    {
      "token": "1234_BzrTPUtYrsY8FobzxM7ed5bo01zEA4jW"
    }
# 🔒ログアウト
    DELETE /sessions/logout
    Authorization: Bearer (token)

## レスポンス

    204 No Content
# ~~新規ユーザー登録~~

adminによってホワイトリストに追加されたメールアドレスを持つユーザー以外は、登録することができない。

# 🔒 ~~ホワイトリストにメールアドレスを追加する~~

## リクエスト

    POST /whitelist
    Content-Type: application/json
    [
      {
        "email": "piyo@example.com"
      }
    ]

## レスポンス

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
# 🔒 ~~ホワイトリストからメールアドレスを削除する~~

`id`に指定したメールアドレスをホワイトリストから削除する
## リクエスト

    DELETE /whitelist/:id

## レスポンス

    204 No Content
# 🔒 ~~ホワイトリストを取得する~~

## リクエスト

    GET /whitelist

## レスポンス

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


# ~~メール検証~~

## リクエスト

    POST /verify
    Content-Type: application/json
    {
      "email": "hoge@example.com"
    }

## レスポンス

    204 No Content

# 目次
   * [<g-emoji class="g-emoji" alias="lock" fallback-src="https://assets-cdn.github.com/images/icons/emoji/unicode/1f512.png">🔒</g-emoji>取得(自分)](#取得自分)
      * [レスポンス](#レスポンス)
   * [指定したユーザーを取得](#指定したユーザーを取得)
      * [レスポンス](#レスポンス-1)
   * [すべてのユーザーを取得](#すべてのユーザーを取得)
      * [レスポンス](#レスポンス-2)
   * [パスワードリセットメールを送信する](#パスワードリセットメールを送信する)
      * [リクエスト](#リクエスト)
      * [レスポンス](#レスポンス-3)
   * [パスワードリセットトークンを検証する](#パスワードリセットトークンを検証する)
      * [リクエスト](#リクエスト-1)
      * [レスポンス](#レスポンス-4)
   * [パスワードをリセットする](#パスワードをリセットする)
      * [リクエスト](#リクエスト-2)
      * [レスポンス](#レスポンス-5)

# 🔒取得(自分)
    GET /user

## レスポンス

    200 OK
    Content-Type: application/json
    {
      "id": 1,
      "name": "hoge",
      "displayName": "ほげ",
      "email": "hoge@example.com",
      "authority": 0
    }

`authority`が`0`のとき一般ユーザー、`1`のときはadmin

# 指定したユーザーを取得
    GET /users/(name)

## レスポンス

    200 OK
    Content-Type: application/json
    {
      "id": 1,
      "name": "hoge",
      "displayName": "ほげ",
      "authority": 0
    }


# すべてのユーザーを取得
    GET /users

## レスポンス

    200 OK
    Content-Type: application/json
    [
      {
        "id": 1,
        "name": "hoge",
        "displayName": "ほげ",
        "authority": 0
      },
      {
        "id": 2,
        "name": "fuga",
        "displayName": "ふが",
        "authority": 0
      }
    ]
# パスワードリセットメールを送信する

指定されたメールアドレスにパスワードリセット用のリンクが送られる。
`https://example.com/#/password_reset/:token`
みたいな感じ。  
例)
`https://example.com/#/password_reset/2NtCy566TteESCFzyNlSpPYgxlu2q5vgWYXOdeoiJZTuxhqP`
## リクエスト

    POST /password_reset
    Content-Type: application/json
    {
      "email": "hoge@example.com"
    }

## レスポンス

    204 No Content
# パスワードリセットトークンを検証する

トークンが有効か検証する。
## リクエスト

    GET /password_reset/:token

## レスポンス

    204 No Content
# パスワードをリセットする

## リクエスト

    POST /password_reset/:token
    Content-Type: application/json
    {
      "password": "new_password"
    }

## レスポンス

    204 No Content

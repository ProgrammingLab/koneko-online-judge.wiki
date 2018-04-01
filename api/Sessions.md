# 目次
   * [ログイン](#ログイン)
      * [リクエスト](#リクエスト)
      * [レスポンス](#レスポンス)
   * [<g-emoji class="g-emoji" alias="lock" fallback-src="https://assets-cdn.github.com/images/icons/emoji/unicode/1f512.png">🔒</g-emoji>ログアウト](#ログアウト)
      * [レスポンス](#レスポンス-1)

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

# API仕様

# 共通すること
## エラー
    Content-Type: application/json
    {
      "message": "hogehoge"
    }
## 認証

`/sessions/login`以外は下のヘッダーをリクエストに含める


    Authorization: Bearer (token)

**例**

    Authorization: Bearer 1234_BzrTPUtYrsY8FobzxM7ed5bo01zEA4jW


# セッション
## ログイン
    POST /sessions/login
    Content-Type: application/json
    {
      "email": "hoge@example.com",
      "password": "hoge"
    }

**レスポンス**

    201 Created
    Content-Type: application/json
    {
      "token": "1234_BzrTPUtYrsY8FobzxM7ed5bo01zEA4jW"
    }
## ログアウト
    DELETE /sessions/logout
    Authorization: Bearer (token)

**レスポンス**

    204 No Content
# ユーザー
## 取得(自分)
    GET /user

**レスポンス**

    200 OK
    Content-Type: application/json
    {
      "name": "hoge",
      "displayName": "ほげ",
      "email": "hoge@example.com",
      "authority": 0
    }

`authority` は`0`のとき一般ユーザー、`1`のときはadmin

## 指定したユーザーを取得
    GET /users/(name)

**レスポンス**

    200 OK
    Content-Type: application/json
    {
      "name": "hoge",
      "displayName": "ほげ",
      "authority": 0
    }


## すべてのユーザーを取得
    GET /users

**レスポンス**

    200 OK
    Content-Type: application/json
    [
      {
        "name": "hoge",
        "displayName": "ほげ",
        "authority": 0
      },
      {
        "name": "fuga",
        "displayName": "ふが",
        "authority": 0
      }
    ]


# 問題
## 問題を作成

コンテスト用ではない新しい問題を作成する。
**リクエスト**

    POST /problems/new
    Content-Type: application/json
    {
      "title": "タイトル",
      "body": "問題文",
      "inputFormat": "入力形式",
      "outputFormat": "出力形式",
      "constraints": "制約",
      "samples": [
        {
          "input": "入力例",
          "output": "出力例"
        }
      ],
      "timeLimit": 1000000000,
      "memoryLimit": 256,
      "judgeType": 0,
      "judgeSourceCode": ""
    }

`timeLimit`の単位はナノ秒、`memoryLimit`の単位はMiB。
時間制限は1秒以上60秒以下、メモリ制限は128MiB以上512MiB以下にする必要がある。
`judgeSourceCode`はオプション(スペシャルジャッジを使うときに必要)。
**JudgeType**

- `0`: 入力ファイルと出力ファイルを使う普通のジャッジ
- `1`: 誤差許容(未実装)
- `2`: スペシャルジャッジ(未実装)。解が一つでない、特別な部分点の計算が必要な問題に使う。`judgeSourceCode`が解の評価器。

**レスポンス**

    201 Created
    Content-Type: application/json
    {
      "id": 810,
      "createdAt": "2014-08-25T00:00:00+09:00",
      "updatedAt": "2014-08-25T00:00:00+09:00",
      "writer": {
        "name": "hoge",
        "displayName": "ほげ",
        "authority": 0
      },
      "title": "タイトル",
      "body": "問題文",
      "inputFormat": "入力形式",
      "outputFormat": "出力形式",
      "constraints": "制約",
      "samples": [
        {
          "input": "入力例",
          "output": "出力例"
        }
      ],
      "timeLimit": 1000000000,
      "memoryLimit": 256,
      "judgeType": 0,
      "judgeSourceCode": "",
      "contestID": 0
    }

コンテスト用の問題ではないので、`contestID`は常に`0`。

## 問題を取得
    GET /problems/:id

**レスポンス**

    200 OK
    Content-Type: application/json
    {
      "id": 810,
      "createdAt": "2014-08-25T00:00:00+09:00",
      "updatedAt": "2014-08-25T00:00:00+09:00",
      "writer": {
        "name": "hoge",
        "displayName": "ほげ",
        "authority": 0
      },
      "title": "タイトル",
      "body": "問題文",
      "inputFormat": "入力形式",
      "outputFormat": "出力形式",
      "constraints": "制約",
      "samples": [
        {
          "input": "入力例",
          "output": "出力例"
        }
      ],
      "timeLimit": 1000000000,
      "memoryLimit": 256,
      "judgeType": 0,
      "judgeSourceCode": "",
      "contestID": 0
    }

`judgeSourceCode`は自分がwriterであったときにしか返されない

## 問題を更新

**リクエスト**

    PUT /problems/:id
    Content-Type: application/json
    {
      "title": "タイトル",
      "body": "問題文",
      "inputFormat": "入力形式",
      "outputFormat": "出力形式",
      "constraints": "制約",
      "samples": [
        {
          "input": "入力例",
          "output": "出力例"
        }
      ],
      "timeLimit": 1000000000,
      "memoryLimit": 256,
      "judgeType": 0,
      "judgeSourceCode": ""
    }

**レスポンス**

    200 OK
    Content-Type: application/json
    {
      "id": 810,
      "createdAt": "2018-01-06T20:32:38+09:00",
      "updatedAt": "2018-01-06T20:32:38+09:00",
      "writer": {
        "name": "hoge",
        "displayName": "ほげ",
        "authority": 0
      },
      "title": "タイトル",
      "body": "問題文",
      "inputFormat": "入力形式",
      "outputFormat": "出力形式",
      "constraints": "制約",
      "samples": [
        {
          "input": "入力例",
          "output": "出力例"
        }
      ],
      "caseSets":[
        {
          "id": 1,
          "createdAt": "2018-01-06T20:32:38+09:00",
          "updatedAt": "2018-01-06T20:32:38+09:00",
          "problemID": 1,
          "point": 0
        }
      ],
      "timeLimit": 1000000000,
      "memoryLimit": 256,
      "judgeType": 0,
      "judgeSourceCode": "",
      "contestID": 0
    }
## 問題を削除
    DELETE /problems/:id

**レスポンス**

    204 No Content
## 複数の問題を取得

コンテスト用ではない問題を取得する
**リクエスト**

    GET /problems

クエリパラメーター

- `minID`: デフォルトは0。idがminID <= idであるような問題を取得する
- `maxID`: idが id <= maxIDであるような問題を取得する。0にすると無視される。デフォルトは0。
- `count`: 最大でcount個の問題を取得する。0にすると無制限。デフォルトは0。 

**レスポンス**

    200 OK
    Content-Type: application/json
    [
      {
        "id": 810,
        "createdAt": "2018-01-06T20:32:38+09:00",
        "updatedAt": "2018-01-06T20:32:38+09:00",
        "writer": {
          "name": "hoge",
          "displayName": "ほげ",
          "authority": 0
        },
        "title": "タイトル",
        "body": "問題文",
        "inputFormat": "入力形式",
        "outputFormat": "出力形式",
        "constraints": "制約",
        "samples": [
          {
            "input": "入力例",
            "output": "出力例"
          }
        ],
        "caseSets":[
          {
            "id": 1,
            "createdAt": "2018-01-06T20:32:38+09:00",
            "updatedAt": "2018-01-06T20:32:38+09:00",
            "problemID": 1,
            "point": 0
          }
        ],
        "timeLimit": 1145141919,
        "memoryLimit": 256,
        "judgeType": 0,
        "judgeSourceCode": "",
        "contestID": 0
      }
    ]
## テストケースをアップロード

テストケースをzipファイルでアップロードする。
各ケースファイルの名前は`input[セット番号]-[ケース番号].txt` `output[セット番号]-[ケース番号].txt`のようにする。
**ディレクトリ構造とファイル名の例**

    /
    ├── input1-1.txt
    ├── input1-2.txt
    ├── input2-1.txt
    ├── input2-2.txt
    ├── input2-3.txt
    ├── output1-1.txt
    ├── output1-2.txt
    ├── output2-1.txt
    ├── output2-2.txt
    └── coutput2-3.txt

**リクエスト**

    POST /problems/:id/cases/upload
    Content-Type: application/zip

**レスポンス**

    200 OK
    Content-Type: application/json
    [
      {
        "id": 5,
        "createdAt": "2018-01-13T14:36:24+09:00",
        "updatedAt": "2018-01-13T14:36:24+09:00",
        "problemID": 1,
        "point": 0
      },
      {
        "id": 6,
        "createdAt": "2018-01-13T14:36:24+09:00",
        "updatedAt": "2018-01-13T14:36:24+09:00",
        "problemID": 1,
        "point": 0
      }
    ]
## 点数の設定

点数はセットごとに設定する。点数は0以上である必要がある。
**リクエスト**

    PUT /problems/:id/cases
    Content-Type: application/json
    [
      10,
      10,
      80
    ]

**レスポンス**

    204 No Content
# コンテスト


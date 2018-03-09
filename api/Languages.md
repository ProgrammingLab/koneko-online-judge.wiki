# 目次
   * [使用可能な言語の取得](#使用可能な言語の取得)
      * [リクエスト](#リクエスト)
      * [レスポンス](#レスポンス)

# 使用可能な言語の取得

## リクエスト

    GET /languages

## レスポンス

    200 OK
    Content-Type: application/json
    [
      {
        "id": 1,
        "displayName": "C++17 (GCC 7.2.0)",
        "compileCommand": "g++ -w -lm -std=gnu++17 -O2 -o main.o main.cpp",
        "execCommand": "./main.o"
      },
      {
        "id": 2,
        "displayName": "C++11 (GCC 7.2.0)",
        "compileCommand": "g++ -w -lm -std=gnu++11 -O2 -o main.o main.cpp",
        "execCommand": "./main.o"
      },
      {
        "id": 3,
        "displayName": "C11 (GCC 7.2.0)",
        "compileCommand": "gcc -w -lm -std=gnu11 -O2 -o main.o main.c",
        "execCommand": "./main.o"
      }
    ]

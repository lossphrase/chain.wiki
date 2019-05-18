# Chain Spec

- [HAL](https://www.ietf.org/archive/id/draft-kelly-json-hal-08.txt) に従います。
- ルートパスは `https://<chain-api>/api/` です。

## 概要

_WIP_

## 共通仕様

- 特に記載がない場合、`Authorization` ヘッダーを用いて有効な認証情報を示す必要があります。
- 指定されたリソースが存在しない場合、サーバーは `404 Not Found` を返却します。ただし、条件による絞り込みを行うリクエストの場合、合致するリソースが存在しない時、空の配列が返却されます。
- `_links` にリンクがない場合、これは空の配列が返却されます。
- `_links` 内の Link オブジェクトには、必ず `type` として [RFC 6838](https://tools.ietf.org/html/rfc6838) 基準の文字列が指定されます。
- `_embedded` に埋め込みリソースがない場合、これは空の配列が返却されます。
- `_embedded` 直下キーには、上記にある `type` が指定されます。
- `_embedded` の中に含まれる `_embedded` は **必ず空にになります**。これは無限再帰を避けるためで、すべて最上位の `_embedded` にマージされます。
- すべてのリソースには、そのリソース自身を表すオブジェクトが含まれています。
- 追加の型定義は以下のとおりです。
  ```ts
  type UUID = string; // UUID v4
  type ISO8601 = string; // ISO8601
  ```
- リクエストが成功した場合、サーバーは **必ず** `1XX（情報）`、`2XX（成功）`、`3XX（リダイレクション）` を返却するようにします。
- リクエストが失敗した場合、サーバーは **必ず** `4XX（クライアントエラー）`、`5XX（サーバーエラー）` を返却します。この時、サーバーはできる限り以下のテンプレートに従ってエラーの原因を返却できるようにします。

  ```json
  {
    "error": {
      "name": "...",
      "message": "..."
    }
  }
  ```

## リソース

以下に示されるリソース名の一部には、 省略のため `type` が置き換えられているものがあります。<br>
例えば、リソース名が `@echo` であれば、本来のリソース名は `application/vnd.lossphrase.chain.echo` となります。

### @echo

```json
{
  "chainIsAvailable": true,
  "chainMotd": "Hello!",
  "chainVersion": "0.0.0",
  "_links": {
    "self": { "href": "/", "type": "application/vnd.lossphrase.chain.echo" },
    "administrators": [
      {
        "href": "/users/bdc2d099-f36f-4b67-ac20-676bb84f57d6",
        "type": "application/vnd.lossphrase.chain.user"
      }
    ]
  },
  "_embedded": {
    "application/vnd.lossphrase.chain.user": ["@user"]
  }
}
```

### @post

#### 例

```json
{
  "id": "09a7ed7e-620a-4080-a98b-bf745749967f",
  "text": "hello",
  "createdAt": "2019-01-01T00:00:00.000Z",
  "updatedAt": "2019-01-01T00:00:00.000Z",
  "_links": {
    "self": {
      "href": "/posts/09a7ed7e-620a-4080-a98b-bf745749967f",
      "type": "application/vnd.lossphrase.chain.post"
    },
    "author": {
      "href": "/users/bdc2d099-f36f-4b67-ac20-676bb84f57d6",
      "type": "application/vnd.lossphrase.chain.user"
    },
    "application": {
      "href": "/applications/b3b6a19a-54ff-4efa-b373-6baa5689c383",
      "type": "application/vnd.lossphrase.chain.application"
    },
    "attachments": [
      {
        "avatar": {
          "href": "/medium/9e93e3aa-e826-457d-a2ad-c5a50bcb83ba",
          "type": "application/vnd.lossphrase.chain.media"
        }
      }
    ]
  },
  "_embedded": {
    "application/vnd.lossphrase.chain.user": ["@user"],
    "application/vnd.lossphrase.chain.application": ["@application"],
    "application/vnd.lossphrase.chain.media": ["@media"]
  }
}
```

### @application

#### 例

```json
{
  "id": "b3b6a19a-54ff-4efa-b373-6baa5689c383",
  "name": "Key",
  "description": "This is client of chain.",
  "createdAt": "2019-01-01T00:00:00.000Z",
  "updatedAt": "2019-01-01T00:00:00.000Z",
  "_links": {
    "self": {
      "href": "/applications/b3b6a19a-54ff-4efa-b373-6baa5689c383",
      "type": "application/vnd.lossphrase.chain.application"
    },
    "author": {
      "href": "/users/bdc2d099-f36f-4b67-ac20-676bb84f57d6",
      "type": "application/vnd.lossphrase.chain.user"
    },
    "uri": {
      "href": "https://<client-website>/intro",
      "type": "text/plain"
    }
  },
  "_embedded": {
    "application/vnd.lossphrase.chain.user": ["@user"]
  }
}
```

### @user

#### 例

```json
{
  "id": "bdc2d099-f36f-4b67-ac20-676bb84f57d6",
  "name": "example",
  "displayName": null,
  "createdAt": "2019-01-01T00:00:00.000Z",
  "updatedAt": "2019-01-01T00:00:00.000Z",
  "_links": {
    "self": {
      "href": "/users/bdc2d099-f36f-4b67-ac20-676bb84f57d6",
      "type": "application/vnd.lossphrase.chain.user"
    },
    "avatar": {
      "href": "/medium/9e93e3aa-e826-457d-a2ad-c5a50bcb83ba",
      "type": "application/vnd.lossphrase.chain.media"
    }
  },
  "_embedded": {
    "application/vnd.lossphrase.chain.media": ["@media"]
  }
}
```

### @media

#### 例

```json
{
  "id": "9e93e3aa-e826-457d-a2ad-c5a50bcb83ba",
  "category": "image",
  "name": "image.png",
  "createdAt": "2019-01-01T00:00:00.000Z",
  "updatedAt": "2019-01-01T00:00:00.000Z",
  "_links": {
    "self": {
      "href": "/medium/9e93e3aa-e826-457d-a2ad-c5a50bcb83ba",
      "type": "application/vnd.lossphrase.chain.media"
    },
    "author": {
      "href": "/users/bdc2d099-f36f-4b67-ac20-676bb84f57d6",
      "type": "application/vnd.lossphrase.chain.user"
    },
    "thumbnails": [
      {
        "href": "/files/914d2010-f805-4b01-9a15-c8ec34d3e8a6",
        "type": "application/vnd.lossphrase.chain.file"
      }
    ],
    "files": [
      {
        "href": "/files/914d2010-f805-4b01-9a15-c8ec34d3e8a6",
        "type": "application/vnd.lossphrase.chain.file"
      }
    ]
  },
  "_embedded": {
    "application/vnd.lossphrase.chain.user": ["@user"],
    "application/vnd.lossphrase.chain.file": ["@file"]
  }
}
```

### @file

#### 例

```json
{
  "id": "914d2010-f805-4b01-9a15-c8ec34d3e8a6",
  "name": "image.png.thumbnail.jpg",
  "size": 1024,
  "createdAt": "2019-01-01T00:00:00.000Z",
  "updatedAt": "2019-01-01T00:00:00.000Z",
  "deletedAt": null,
  "_links": {
    "self": {
      "href": "/files/914d2010-f805-4b01-9a15-c8ec34d3e8a6",
      "type": "application/vnd.lossphrase.chain.file"
    },
    "uri": {
      "href": "https://<image-host>/files/.../image.png.thumbnail.jpg",
      "type": "image/jpg"
    }
  },
  "_embedded": {}
}
```

...

**WIP**

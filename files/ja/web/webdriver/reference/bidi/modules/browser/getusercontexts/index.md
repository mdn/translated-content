---
title: "`browser.getUserContexts` コマンド"
short-title: getUserContexts
slug: Web/WebDriver/Reference/BiDi/Modules/browser/getUserContexts
l10n:
  sourceCommit: 1db2c61210860e17e452e21122280b76a7dcffb6
---

`browser.getUserContexts` [コマンド](/ja/docs/Web/WebDriver/Reference/BiDi/Modules#コマンド)は、[`browser`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser) モジュールに属し、ブラウザー内に現在あるすべての[ユーザーコンテキスト](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser#ユーザーコンテキスト)の一覧を返します。

## 構文

```json-nolint
{
  "method": "browser.getUserContexts",
  "params": {}
}
```

### 引数

引数はありません。ただし、`params` フィールドを含め、空のオブジェクト (`{}`) を設定する必要があります。

### 返値

レスポンスの `result` オブジェクトに含まれる次のフィールドは、ブラウザー内のユーザーコンテキストを表します。

- `userContexts`
  - : 1 つ以上のオブジェクトからなる配列です。それぞれのオブジェクトは次のフィールドを持ちます。
    - `userContext`
      - : ユーザーコンテキストを一意に識別する ID を含む文字列です。デフォルトのユーザーコンテキストの値は `"default"` です。これは常に存在し、削除できないため、この配列が空になることはありません。

## 例

### ユーザーコンテキストの一覧の取得

WebDriver BiDi 接続と[アクティブなセッション](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/new)がある状態で、すべてのユーザーコンテキストの一覧を取得するため、次のメッセージを送信します。

```json
{
  "id": 1,
  "method": "browser.getUserContexts",
  "params": {}
}
```

デフォルトのユーザーコンテキストだけが存在する場合、ブラウザーは次のように応答します。

```json
{
  "id": 1,
  "type": "success",
  "result": {
    "userContexts": [
      {
        "userContext": "default"
      }
    ]
  }
}
```

### 追加のユーザーコンテキスト作成後に一覧を取得

[`browser.createUserContext`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser/createUserContext) でいくつかのユーザーコンテキストを作成した後、すべてを一覧表示するには、次のメッセージを送信します。

```json
{
  "id": 2,
  "method": "browser.getUserContexts",
  "params": {}
}
```

ブラウザーは、デフォルトのユーザーコンテキストも含め、すべてのユーザーコンテキストを次のように返します。

```json
{
  "id": 2,
  "type": "success",
  "result": {
    "userContexts": [
      {
        "userContext": "default"
      },
      {
        "userContext": "4e4b1f6d-3f1a-4b2e-9f8c-1a2b3c4d5e6f"
      },
      {
        "userContext": "7d9e2a1b-5c3f-4e6d-8a7b-2c1d0e9f8a7b"
      }
    ]
  }
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`session.new`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/new) コマンド
- [`browser.createUserContext`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser/createUserContext) コマンド
- [`browser.removeUserContext`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser/removeUserContext) コマンド

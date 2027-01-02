---
title: "`browser.setDownloadBehavior` コマンド"
short-title: setDownloadBehavior
slug: Web/WebDriver/Reference/BiDi/Modules/browser/setDownloadBehavior
l10n:
  sourceCommit: e5999f9b30c19ca727cbf28ec254f2111f7d36c8
---

`browser.setDownloadBehavior` [コマンド](/ja/docs/Web/WebDriver/Reference/BiDi/Modules#コマンド)は、[`browser`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser) モジュールに属し、指定したフォルダーへのファイルのダウンロードを許可、ファイルのダウンロードをすべてブロック、またはブラウザーのデフォルト値に動作をリセットすることができます。動作は、すべての[ユーザーコンテキスト](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser#ユーザーコンテキスト)または一部のユーザーコンテキストに設定できます。

## 構文

```json-nolint
/* 必須の引数あり */
{
  "method": "browser.setDownloadBehavior",
  "params": {
    "downloadBehavior": {
      "type": "allowed",
      "destinationFolder": "/tmp/downloads"
    }
  }
}

/* 必須の引数とオプションの引数あり */
{
  "method": "browser.setDownloadBehavior",
  "params": {
    "downloadBehavior": {
      "type": "allowed",
      "destinationFolder": "/tmp/downloads"
    },
    "userContexts": ["4e4b1f6d-3f1a-4b2e-9f8c-1a2b3c4d5e6f"]
  }
}
```

### 引数

`params` フィールドには、次の引数が含まれます。

- `downloadBehavior`
  - : 次のフィールドを持つオブジェクトです。ブラウザーの既定のダウンロード動作にリセットするには、`null` を指定します。
    - `type`
      - : ダウンロードを許可するかブロックするかを指定する文字列です。許可された値は次の通りです。
        - `"allowed"`: ダウンロードが許可されます。この値を設定する場合、`destinationFolder` フィールドは必須です。
        - `"denied"`: ダウンロードがブロックされます。
    - `destinationFolder`
      - : ダウンロードしたファイルの保存先フォルダーのパスを指定する文字列です。
        このフィールドは `type` が `"allowed"` の場合に必要です。
- `userContexts` {{optional_inline}}
  - : ダウンロード動作を適用する[ユーザーコンテキスト](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser#ユーザーコンテキスト)の ID である文字列の配列です。
    ユーザーコンテキスト ID は、[`browser.createUserContext`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser/createUserContext) や [`browser.getUserContexts`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser/getUserContexts) などのコマンドが返します。
    - 指定すると、指定したダウンロード動作がリスト内の各ユーザーコンテキストに適用されます。`downloadBehavior` が `null` の場合、リスト内の各ユーザーコンテキストに対するコンテキスト別の上書き設定がリセットされます。
    - 指定しない場合、指定したダウンロード動作はグローバルな既定値としてすべてのユーザーコンテキストに適用されます。

### 返値

レスポンスの `result` フィールドは空のオブジェクト (`{}`) です。

### エラー

- [`invalid argument`](/ja/docs/Web/WebDriver/Reference/Errors/InvalidArgument)
  - : 必須の引数が指定されていないか、型が無効です。
- `unsupported operation`
  - : ブラウザーが指定されたダウンロード動作に対応していません。
- `no such user context`
  - : 指定されたユーザーコンテキスト ID に一致するユーザーコンテキストが見つかりません。

## 例

### 特定のフォルダーへのダウンロードを許可

[WebDriver BiDi 接続](/ja/docs/Web/WebDriver/How_to/Create_BiDi_connection)と[アクティブなセッション](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/new)がある状態で、グローバルなダウンロード動作を設定し、特定のフォルダーにダウンロードするには、次のメッセージを送信します。

```json
{
  "id": 1,
  "method": "browser.setDownloadBehavior",
  "params": {
    "downloadBehavior": {
      "type": "allowed",
      "destinationFolder": "/home/user/downloads"
    }
  }
}
```

ブラウザーは次のように応答します。

```json
{
  "id": 1,
  "type": "success",
  "result": {}
}
```

### 複数のユーザーコンテキストでダウンロードを許可

複数のユーザーコンテキストでダウンロードを許可するには、[`browser.createUserContext`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser/createUserContext) または [`browser.getUserContexts`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser/getUserContexts) を使用してユーザーコンテキスト ID を取得し、指定したフォルダーにダウンロードするよう次のメッセージを送信します。

```json
{
  "id": 2,
  "method": "browser.setDownloadBehavior",
  "params": {
    "downloadBehavior": {
      "type": "allowed",
      "destinationFolder": "/home/user/downloads/user-context"
    },
    "userContexts": [
      "4e4b1f6d-3f1a-4b2e-9f8c-1a2b3c4d5e6f",
      "9c2d8e45-fb12-4a67-bc34-567890abcdef"
    ]
  }
}
```

ブラウザーは次のように応答します。

```json
{
  "id": 2,
  "type": "success",
  "result": {}
}
```

### 特定のユーザーコンテキストでダウンロードをブロック

特定のユーザーコンテキストでダウンロードをブロックするには、まず [`browser.createUserContext`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser/createUserContext) または [`browser.getUserContexts`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser/getUserContexts) を使用してユーザーコンテキスト ID を取得します。それから次のメッセージを送信します。

```json
{
  "id": 3,
  "method": "browser.setDownloadBehavior",
  "params": {
    "downloadBehavior": {
      "type": "denied"
    },
    "userContexts": ["4e4b1f6d-3f1a-4b2e-9f8c-1a2b3c4d5e6f"]
  }
}
```

ブラウザーは次のように応答します。

```json
{
  "id": 3,
  "type": "success",
  "result": {}
}
```

### ダウンロード動作をブラウザーの既定値にリセット

グローバルなダウンロード動作をブラウザーの既定値に戻すには、次のメッセージを送信します。

```json
{
  "id": 4,
  "method": "browser.setDownloadBehavior",
  "params": {
    "downloadBehavior": null
  }
}
```

ブラウザーは次のように応答します。

```json
{
  "id": 4,
  "type": "success",
  "result": {}
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`browser.createUserContext`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser/createUserContext) コマンド
- [`browser.getUserContexts`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser/getUserContexts) コマンド

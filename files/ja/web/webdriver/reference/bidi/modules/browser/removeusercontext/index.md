---
title: "`browser.removeUserContext` コマンド"
short-title: removeUserContext
slug: Web/WebDriver/Reference/BiDi/Modules/browser/removeUserContext
l10n:
  sourceCommit: ef8c3806c33f2b1d9d381f4fe3b643b5af5e3d22
---

`browser.removeUserContext` [コマンド](/ja/docs/Web/WebDriver/Reference/BiDi/Modules#コマンド)は、[`browser`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser) モジュールに属し、指定された[ユーザーコンテキスト](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser#ユーザーコンテキスト)と、それに属するすべてのウィンドウ内のタブを削除します。タブは [`beforeunload`](/ja/docs/Web/API/Window/beforeunload_event) イベントハンドラー関数を実行せずに閉じられます。

> [!WARNING]
> このコマンドは元に戻せません。ユーザーコンテキストに関連付けられたすべてのストレージは永久に削除されます。

## 構文

```json-nolint
{
  "method": "browser.removeUserContext",
  "params": {
    "userContext": "4e4b1f6d-3f1a-4b2e-9f8c-1a2b3c4d5e6f"
  }
}
```

### 引数

`params` フィールドには、次の引数が含まれます。

- `userContext`
  - : 削除するユーザーコンテキストの ID を含む文字列です。ユーザーコンテキスト ID は、[`browser.createUserContext`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser/createUserContext) や [`browser.getUserContexts`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser/getUserContexts) などのコマンドが返します。デフォルトのユーザーコンテキスト (`"default"`) は削除できません。

### 返値

レスポンスの `result` フィールドは空のオブジェクト (`{}`) です。

### エラー

- [`invalid argument`](/ja/docs/Web/WebDriver/Reference/Errors/InvalidArgument)
  - : `userContext` フィールドが `"default"` です。デフォルトのユーザーコンテキストは削除できません。
- `no such user context`
  - : 指定されたユーザーコンテキスト ID に一致するユーザーコンテキストが見つかりません。

## 例

### ユーザーコンテキストの削除

WebDriver BiDi 接続と[アクティブなセッション](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/new)があるとします。[`browser.createUserContext` コマンドでユーザーコンテキストを作成](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser/createUserContext)した後、削除するには次のメッセージを送信します。

```json
{
  "id": 1,
  "method": "browser.removeUserContext",
  "params": {
    "userContext": "4e4b1f6d-3f1a-4b2e-9f8c-1a2b3c4d5e6f"
  }
}
```

ブラウザーは、削除に成功すると次のように応答します。

```json
{
  "id": 1,
  "type": "success",
  "result": {}
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`session.new`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/new) コマンド
- [`browser.createUserContext`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser/createUserContext) コマンド
- [`browser.getUserContexts`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser/getUserContexts) コマンド
- [`browser.close`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser/close) コマンド
- [`session.end`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/end) コマンド

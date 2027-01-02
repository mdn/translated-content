---
title: "`browser.close` コマンド"
short-title: close
slug: Web/WebDriver/Reference/BiDi/Modules/browser/close
l10n:
  sourceCommit: 8626312a42264212095783a26ec0fb1f8d80487b
---

`browser.close` [コマンド](/ja/docs/Web/WebDriver/Reference/BiDi/Modules#コマンド)は [`browser`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser) モジュールに属し、ブラウザーを閉じて、アクティブなすべての WebDriver セッションを終了します。タブは [`beforeunload`](/ja/docs/Web/API/Window/beforeunload_event) イベントハンドラー関数を実行せずに閉じられます。レスポンスは、WebSocket 接続が閉じられる前に送信されます。

## 構文

```json-nolint
{
  "method": "browser.close",
  "params": {}
}
```

### 引数

なし。ただし、`params` フィールドを含め、その値を空のオブジェクト (`{}`) に設定する必要があります。

### 返値

レスポンスの `result` フィールドは空のオブジェクト (`{}`) です。

### エラー

- `unable to close browser`
  - : コマンドの送信時に、ほかのアクティブな WebDriver セッションが開いています。
    ブラウザーは、閉じる処理を続行する前に、このエラーを返すことがあります。

## 例

### ブラウザーを閉じる

[WebDriver BiDi 接続](/ja/docs/Web/WebDriver/How_to/Create_BiDi_connection)と[アクティブなセッション](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/new)がある状態で、ブラウザーを閉じるには次のメッセージを送信します。

```json
{
  "id": 1,
  "method": "browser.close",
  "params": {}
}
```

閉じる前に、ブラウザーは次のように成功を応答します。

```json
{
  "id": 1,
  "type": "success",
  "result": {}
}
```

レスポンスの後、ブラウザーがシャットダウンすると WebSocket 接続が閉じられます。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`session.new`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/new) コマンド
- [`session.end`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/end) コマンド
- [`browser.createUserContext`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser/createUserContext) コマンド
- [`browser.getUserContexts`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser/getUserContexts) コマンド
- [`browser.removeUserContext`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser/removeUserContext) コマンド

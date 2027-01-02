---
title: "`session.end` コマンド"
short-title: end
slug: Web/WebDriver/Reference/BiDi/Modules/session/end
l10n:
  sourceCommit: 513146a616213fee548fdcf72dc1359030eb3395
---

`session.end` [コマンド](/ja/docs/Web/WebDriver/Reference/BiDi/Modules#コマンド)は [`session`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session) モジュールに属し、クライアントとブラウザーの現在の BiDi セッションを終了します。

## 構文

```json-nolint
{
  "method": "session.end",
  "params": {}
}
```

### 引数

なし。ただし、`params` フィールドを含め、その値を空のオブジェクト (`{}`) に設定する必要があります。

### 返値

レスポンスの `result` フィールドは空のオブジェクト (`{}`) です。

## 例

### ブラウザーとの自動化セッションを終了する

[WebDriver BiDi 接続](/ja/docs/Web/WebDriver/How_to/Create_BiDi_connection)が確立されている状態で、現在のセッションを終了するには次のメッセージを送信します。

```json
{
  "id": 2,
  "method": "session.end",
  "params": {}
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

成功レスポンスは、WebSocket 接続が閉じられる前に受信します。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`session.new`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/new) コマンド
- [`session.status`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/status) コマンド

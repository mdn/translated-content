---
title: "`session.status` コマンド"
short-title: status
slug: Web/WebDriver/Reference/BiDi/Modules/session/status
l10n:
  sourceCommit: 9703f3f0a1ae56e4e40af5505451f96c78495cb9
---

`session.status` [コマンド](/ja/docs/Web/WebDriver/Reference/BiDi/Modules#コマンド)は [`session`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session) モジュールに属し、ブラウザーが新しい BiDi セッションを作成できるかに関する情報を返します。任意のメタ情報を追加で含めることもできます。

このコマンドは、新しいセッションを作成する前にブラウザーの状態を確認するために使用されるため、すでにアクティブなセッションがない状態で実行されます（BiDi では、このようなコマンドを静的コマンドと呼びます）。

## 構文

```json-nolint
{
  "method": "session.status",
  "params": {}
}
```

### 引数

なし。ただし、`params` フィールドを含め、その値を空のオブジェクト (`{}`) に設定する必要があります。

### 返値

レスポンスの `result` オブジェクトにある次のフィールドは、ブラウザーの現在の状態を表します。

- `message`
  - : ブラウザーの現在の状態に関する情報を含む文字列です。
- `ready`
  - : ブラウザーが新しいセッションを作成できる状態かどうかを示す論理値です。
    - `true`: ブラウザーは新しいセッションを作成できます。
    - `false`: ブラウザーはすでにアクティブなセッションを持っているか、セッションの作成が失敗する状態になっているため、新しいセッションを受け入れられません。

## 例

### セッション作成前にブラウザーの状態を確認する

[WebDriver BiDi 接続](/ja/docs/Web/WebDriver/How_to/Create_BiDi_connection)が確立されている状態で、ブラウザーが新しいセッションを作成できるか確認するには、次のメッセージを送信します。

```json
{
  "id": 1,
  "method": "session.status",
  "params": {}
}
```

ブラウザーが利用可能な場合、次のように応答します。

```json
{
  "id": 1,
  "type": "success",
  "result": {
    "ready": true,
    "message": ""
  }
}
```

ブラウザーにすでにアクティブなセッションがある場合、レスポンスは次のようになります。

```json
{
  "id": 1,
  "type": "success",
  "result": {
    "ready": false,
    "message": "Session already started"
  }
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`session.new`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/new) コマンド
- [`session.end`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/end) コマンド

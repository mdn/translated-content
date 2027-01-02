---
title: "`browsingContext.activate` コマンド"
short-title: activate
slug: Web/WebDriver/Reference/BiDi/Modules/browsingContext/activate
l10n:
  sourceCommit: ef8c3806c33f2b1d9d381f4fe3b643b5af5e3d22
---

`browsingContext.activate` [コマンド](/ja/docs/Web/WebDriver/Reference/BiDi/Modules#コマンド)は [`browsingContext`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext) モジュールに属し、[最上位コンテキスト](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext#最上位コンテキスト)を前面に表示してフォーカスを与えます。

## 構文

```json-nolint
{
  "method": "browsingContext.activate",
  "params": {
    "context": "93ee5bd6-d256-4608-a002-9a8995cc0e5f"
  }
}
```

### 引数

`params` フィールドには次のものが含まれます。

- `context`
  - : 前面に表示してフォーカスを与える[最上位コンテキスト](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext#最上位コンテキスト)の ID を含む文字列です。
    コンテキスト ID は、[`browsingContext.getTree`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/getTree)などのコマンドによって返されます。

### 返値

レスポンスの `result` フィールドは空のオブジェクト (`{}`) です。

### エラー

- [`invalid argument`](/ja/docs/Web/WebDriver/Reference/Errors/InvalidArgument)
  - : 必須の引数がないか、型が不正です。
    `context` に指定したコンテキストが最上位コンテキストでない場合にも、このエラーが返されます。
- `no such frame`
  - : 指定したコンテキスト ID を持つコンテキストが見つかりません。
- `unsupported operation`
  - : ブラウザーはコンテキストを前面に表示できません。

## 例

### バックグラウンドのタブをアクティブ化

次の例は、バックグラウンドのタブをアクティブ化する方法を示します。

[WebDriver BiDi 接続](/ja/docs/Web/WebDriver/How_to/Create_BiDi_connection)と[アクティブなセッション](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/new)がある状態で、`background: true` を指定して [`browsingContext.create`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/create) によりバックグラウンドにタブを作成すると、タブのコンテキスト ID が返されます。このタブをアクティブ化するには、次のメッセージを送信します。

```json
{
  "id": 1,
  "method": "browsingContext.activate",
  "params": {
    "context": "5e5e96e8-5247-4f22-9b35-a4a2d841cbaa"
  }
}
```

ブラウザーはタブを前面に表示し、次のように応答します。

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

- [`browsingContext.close`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/close) コマンド
- [`browsingContext.create`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/create) コマンド
- [`browsingContext.getTree`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/getTree) コマンド

---
title: "`browsingContext.close` コマンド"
short-title: close
slug: Web/WebDriver/Reference/BiDi/Modules/browsingContext/close
l10n:
  sourceCommit: 6cb739dac09c71c59f78190a43d13247835f878e
---

`browsingContext.close` [コマンド](/ja/docs/Web/WebDriver/Reference/BiDi/Modules#コマンド)は [`browsingContext`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext) モジュールに属し、指定された[最上位コンテキスト](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext#最上位コンテキスト)を閉じます。

## 構文

```json-nolint
/* 必須の引数あり */
{
  "method": "browsingContext.close",
  "params": {
    "context": "93ee5bd6-d256-4608-a002-9a8995cc0e5f"
  }
}

/* 必須の引数とオプションの引数あり */
{
  "method": "browsingContext.close",
  "params": {
    "context": "93ee5bd6-d256-4608-a002-9a8995cc0e5f",
    "promptUnload": true
  }
}
```

### 引数

`params` フィールドには次のものが含まれます。

- `context`
  - : 閉じる[最上位コンテキスト](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext#最上位コンテキスト)の ID を含む文字列です。
    コンテキスト ID は、[`browsingContext.getTree`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/getTree)などのコマンドによって返されます。
- `promptUnload` {{optional_inline}}
  - : コンテキストを閉じる前にブラウザーが [`beforeunload`](/ja/docs/Web/API/Window/beforeunload_event) イベントハンドラーを実行するかどうかを示す論理値です。
    - `false`: 指定されたコンテキストは、`beforeunload` イベントハンドラーを実行せず直ちに閉じられます。これがデフォルトです。
    - `true`: ブラウザーは指定されたコンテキストを閉じる前に、`beforeunload` イベントハンドラーを実行します。
      発生するプロンプトは、[`session.new`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/new#unhandledpromptbehavior) コマンドで指定される `unhandledPromptBehavior` キャパビリティで定義された方法で処理されます。

### 返値

レスポンスの `result` フィールドは空のオブジェクト (`{}`) です。

### エラー

- [`invalid argument`](/ja/docs/Web/WebDriver/Reference/Errors/InvalidArgument)
  - : 必須の引数がないか、型が不正です。
    `context` に指定したコンテキストが最上位コンテキストでない場合にも、このエラーが返されます。
- `no such frame`
  - : 指定したコンテキスト ID を持つコンテキストが見つかりません。

## 例

### ページのアンロードプロンプトを表示してタブを閉じる

次の例は、タブを閉じる前に [`beforeunload`](/ja/docs/Web/API/Window/beforeunload_event) イベントハンドラーを実行できるようにしてタブを閉じる方法を示します。

[WebDriver BiDi 接続](/ja/docs/Web/WebDriver/How_to/Create_BiDi_connection)があるとします。ブラウザーが確認プロンプトを自動的に受け入れるように、`unhandledPromptBehavior` キャパビリティの `default` フィールドを `"accept"` に設定して [`session.new`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/new) によりセッションを作成します。
まず [`browsingContext.getTree`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/getTree)を使用してコンテキスト ID を取得し、次のメッセージを送信します。

```json
{
  "id": 1,
  "method": "browsingContext.close",
  "params": {
    "context": "5e5e96e8-5247-4f22-9b35-a4a2d841cbaa",
    "promptUnload": true
  }
}
```

ブラウザーはコンテキストを閉じ、次のように応答します。

```json
{
  "id": 1,
  "type": "success",
  "result": {}
}
```

`promptUnload` が `true` の場合、ブラウザーは閉じる前にページ上の `beforeunload` ハンドラーを実行します。
確認プロンプトが表示された場合は、`session.new` に定義された `unhandledPromptBehavior` 設定に基づいて自動的に受け入れられます。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`browsingContext.activate`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/activate) コマンド
- [`browsingContext.create`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/create) コマンド
- [`browsingContext.getTree`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/getTree) コマンド
- [`browsingContext.contextDestroyed`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/contextDestroyed) イベント

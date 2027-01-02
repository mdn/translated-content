---
title: "`log.entryAdded` イベント"
short-title: entryAdded
slug: Web/WebDriver/Reference/BiDi/Modules/log/entryAdded
l10n:
  sourceCommit: 8a86bbb9816f718762fa855d78b92e5525c0d520
---

`log.entryAdded` [イベント](/ja/docs/Web/WebDriver/Reference/BiDi/Modules#イベント)は [`log`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/log) モジュールに属し、コンソール API の呼び出しまたは処理されなかった JavaScript エラーからブラウザーに新しいログ項目が作成されたときに発生します。

## イベントデータ

イベント通知内の `params` フィールドはログ項目オブジェクトです。ログの発生元に基づき、ログ項目オブジェクトには `"console"` または `"javascript"` の異なる型があります。各型には、そのソース固有の追加フィールドが含まれる場合があります。

### 共通フィールド

すべてのログ項目オブジェクトには、次のフィールドがあります。

- `level`
  - : ログ項目の重要度を示す文字列です。次のいずれかの値になります。
    - `"debug"`: デバッグレベルのメッセージです（{{domxref("console/debug_static", "console.debug()")}} または {{domxref("console/trace_static", "console.trace()")}}）。
    - `"info"`: 情報メッセージです（{{domxref("console/log_static", "console.log()")}}、{{domxref("console/info_static", "console.info()")}}、およびより詳細なレベルを生成しない[その他のコンソールメソッド](/ja/docs/Web/API/console)）。
    - `"warn"`: 警告メッセージです（{{domxref("console/warn_static", "console.warn()")}}）。
    - `"error"`: エラーメッセージです（{{domxref("console/error_static", "console.error()")}} または {{domxref("console/assert_static", "console.assert()")}}）。
- `source`
  - : ログ項目が作成された[レルム](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/script#レルム)を識別するオブジェクトです。次のフィールドがあります。
    - `realm`
      - : レルムの ID を含む文字列です。
    - `context` {{optional_inline}}
      - : ログエントリーが作成された[コンテキスト](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext#コンテキスト)の ID を含む文字列です。
    - `userContext` {{optional_inline}}
      - : スクリプト関連のイベントが発生した[ユーザーコンテキスト](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser#ユーザーコンテキスト)の ID を含む文字列です。
- `stackTrace` {{optional_inline}}
  - : ログ項目が作成された時点の JavaScript スタックを表すオブジェクトです。
    次のフィールドがあります。
    - `callFrames`
      - : 0 個以上のスタックフレームオブジェクトの配列です。
        各オブジェクトには次のフィールドがあります。
        - `columnNumber`
          - : 実行されたコードの、0 始まりの列番号を含む負ではない整数です。
        - `functionName`
          - : 実行中の関数の名前を含む文字列です。
        - `lineNumber`
          - : 実行されたコードの、0 始まりの行番号を含む負ではない整数です。
        - `url`
          - : スクリプトの URL を含む文字列です。
- `text`
  - : ログメッセージを含む文字列です。利用できない場合は `null` です。コンソール項目では、文字列化されたすべての引数をスペースで連結したものです。JavaScript エラーでは、一般的にはエラーメッセージです。
    正確な形式はブラウザーによって異なるため、テストでのアサーションにこの値を使用しないでください。
- `timestamp`
  - : ログ項目が作成された時刻を、エポックからの経過ミリ秒数 ({{jsxref("Date.now()")}})で表す、負ではない整数です。
- `type`
  - : ログ項目のソースを識別する文字列です。次のいずれかの値になります。
    - `"console"`: コンソール API メソッドの呼び出し（例: {{domxref("console/log_static", "console.log()")}}、{{domxref("console/warn_static", "console.warn()")}}）からログ項目が生成されたことを示します。この型のログ項目オブジェクトには[追加フィールド](#console-ログ項目のフィールド)があります。
    - `"javascript"`: 処理されなかった JavaScript エラーからログ項目が生成されたことを示します。

### `"console"` ログ項目のフィールド

[共通フィールド](#共通フィールド)に加え、`"type": "console"` のログ項目オブジェクトには次のフィールドがあります。

- `args`
  - : コンソールメソッドに渡された引数を表すオブジェクトの配列です。各オブジェクトには `type` フィールド（`"string"`、`"number"`、`"boolean"`、`"array"` など）と、省略可能な `value`、`handle`、`internalId` フィールドがあります。
- `method`
  - : 呼び出されたコンソールメソッドの名前を含む文字列です（例: `"log"`、`"error"`、`"assert"`、`"debug"`、`"trace"`、`"warn"`）。

## 例

### コンソールログのイベントを受け取る

[WebDriver BiDi 接続](/ja/docs/Web/WebDriver/How_to/Create_BiDi_connection)があり、`log.entryAdded` への[サブスクリプション](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/subscribe)が有効な状態で、スクリプトが `console.log("hello", [1, true, "foo"])` を評価すると、ブラウザーは `log.entryAdded` イベントを送信します。

```json
{
  "type": "event",
  "method": "log.entryAdded",
  "params": {
    "type": "console",
    "method": "log",
    "source": {
      "realm": "7c37f4c0-abcd-1234-ef56-789012345678",
      "context": "6B3D5B3A-6571-432B-8E96-E53B5C2ECBB5"
    },
    "args": [
      {
        "type": "string",
        "value": "hello"
      },
      {
        "type": "array",
        "value": [
          { "type": "number", "value": 1 },
          { "type": "boolean", "value": true },
          { "type": "string", "value": "foo" }
        ]
      }
    ],
    "level": "info",
    "text": "hello 1,true,foo",
    "timestamp": 1712345678901,
    "stackTrace": {
      "callFrames": [
        {
          "columnNumber": 8,
          "functionName": "",
          "lineNumber": 1,
          "url": "https://example.com/app.js"
        }
      ]
    }
  }
}
```

### コンソール警告のイベントを受け取る

[WebDriver BiDi 接続](/ja/docs/Web/WebDriver/How_to/Create_BiDi_connection)があり、`log.entryAdded` への[サブスクリプション](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/subscribe)が有効な状態で、スクリプトが `console.warn("something went wrong")` を評価すると、ブラウザーは `log.entryAdded` イベントを送信します。

```json
{
  "type": "event",
  "method": "log.entryAdded",
  "params": {
    "type": "console",
    "method": "warn",
    "source": {
      "realm": "7c37f4c0-abcd-1234-ef56-789012345678",
      "context": "6B3D5B3A-6571-432B-8E96-E53B5C2ECBB5"
    },
    "args": [
      {
        "type": "string",
        "value": "something went wrong"
      }
    ],
    "level": "warn",
    "text": "something went wrong",
    "timestamp": 1712345678950,
    "stackTrace": {
      "callFrames": [
        {
          "columnNumber": 8,
          "functionName": "",
          "lineNumber": 1,
          "url": "https://example.com/app.js"
        }
      ]
    }
  }
}
```

### 処理されなかった JavaScript エラーのイベントを受け取る

[WebDriver BiDi 接続](/ja/docs/Web/WebDriver/How_to/Create_BiDi_connection)があり、`log.entryAdded` への[サブスクリプション](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/subscribe)が有効な状態で、処理されなかった JavaScript エラーが発生すると、ブラウザーは `log.entryAdded` イベントを送信します。

```json
{
  "type": "event",
  "method": "log.entryAdded",
  "params": {
    "type": "javascript",
    "level": "error",
    "source": {
      "realm": "7c37f4c0-abcd-1234-ef56-789012345678",
      "context": "6B3D5B3A-6571-432B-8E96-E53B5C2ECBB5"
    },
    "text": "ReferenceError: undefinedVariable is not defined",
    "timestamp": 1712345679100,
    "stackTrace": {
      "callFrames": [
        {
          "columnNumber": 27,
          "functionName": "",
          "lineNumber": 3,
          "url": "https://example.com/app.js"
        },
        {
          "columnNumber": 18,
          "functionName": "",
          "lineNumber": 3,
          "url": "https://example.com/app.js"
        }
      ]
    }
  }
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`session.subscribe`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/subscribe) コマンド
- [`console`](/ja/docs/Web/API/console) API

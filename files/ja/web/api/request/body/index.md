---
title: "Request: body プロパティ"
short-title: body
slug: Web/API/Request/body
l10n:
  sourceCommit: 95a197a1ae461ae1413824c702c99812ed2e42a6
---

{{APIRef("Fetch API")}}{{AvailableInWorkers}}

**`body`** は {{domxref("Request")}} インターフェイスの読み取り専用プロパティで、リクエストの本体を含む {{domxref("ReadableStream")}}、またはリクエストに本体がない場合は `null` を返します。

## 値

リクエストに本体がない場合は {{domxref("ReadableStream")}} または [`null`](/ja/docs/Web/JavaScript/Reference/Operators/null) です。

## 解説

本体は、{{domxref("Request.Request", "Request()")}} コンストラクターまたは {{domxref("Window.fetch()", "fetch()")}} メソッドの [`body`](/ja/docs/Web/API/RequestInit#body) オプションを使用して設定します。文字列、{{domxref("Blob")}}、{{domxref("FormData")}} オブジェクトなど、いくつかの型で指定できますが、このプロパティは常にバイトのストリームとして返します。本体を `ReadableStream` として指定した場合、このプロパティは同じストリームを返します。

`GET` または `HEAD` メソッドを使用するリクエストは本体を持つことができないため、これらのリクエストではこのプロパティは常に `null` です。

ストリームから一度読み取ると本体は消費されます。{{domxref("Request.bodyUsed")}} は `true` になり、リクエストは `fetch()` で送信できなくなります。

## 例

### リクエストの本体を取得する

この例では、本体を文字列として指定し、`body` が文字列のバイトを含むストリームを返します。

```js
const request = new Request("/myEndpoint", {
  method: "POST",
  body: "Hello world",
});

request.body; // ReadableStream
```

### ストリーミングされた本体を取得する

この例では、本体を `ReadableStream` として指定するため、`body` は同じストリームを返します。

```js
const stream = new ReadableStream({
  start(controller) {
    controller.enqueue(new TextEncoder().encode("Hello world"));
    controller.close();
  },
});

const request = new Request("/upload", {
  method: "POST",
  body: stream,
  duplex: "half",
});

console.log(request.body === stream); // true
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("Request.bodyUsed")}}
- {{domxref("Request.duplex")}}
- [リクエスト本体のストリーミング](/ja/docs/Web/API/Fetch_API/Using_Fetch#リクエスト本体のストリーミング)

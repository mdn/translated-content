---
title: "Request: duplex プロパティ"
short-title: duplex
slug: Web/API/Request/duplex
l10n:
  sourceCommit: 95a197a1ae461ae1413824c702c99812ed2e42a6
---

{{APIRef("Fetch API")}}{{AvailableInWorkers}}

**`duplex`** は {{domxref("Request")}} インターフェイスの読み取り専用プロパティで、リクエストの双方向通信モードを返します。

仕様では半二重リクエストのみ許可されています。つまり、ブラウザーはレスポンスを処理する前にリクエスト全体を送信しなければなりません。

## 値

以下の値を取りうる文字列です。

- `"half"`
  - : ブラウザーはレスポンスを処理する前にリクエスト全体を送信しなければなりません。

## 例

### リクエストの双方向通信モードをチェック

```js
const stream = new ReadableStream({/* ... */});
const request = new Request("/upload", {
  method: "POST",
  body: stream,
  duplex: "half", // ストリーミングリクエストで必要
});

console.log(request.duplex); // "half"
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [フェッチ API](/ja/docs/Web/API/Fetch_API)
- {{domxref("Request.Request", "Request()")}} コンストラクター
- [`RequestInit.duplex`](/ja/docs/Web/API/RequestInit#duplex) （リクエストオプション）
- [リクエストボディのストリーミング](/ja/docs/Web/API/Fetch_API/Using_Fetch#リクエストボディのストリーミング)

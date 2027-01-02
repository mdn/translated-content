---
title: WebTransportDatagramDuplexStream
slug: Web/API/WebTransportDatagramDuplexStream
l10n:
  sourceCommit: 6520bd72ab19f400d537db7a53514f08a589301b
---

{{APIRef("WebTransport API")}}{{SecureContext_Header}} {{AvailableInWorkers}}

**`WebTransportDatagramDuplexStream`** は{{domxref("WebTransport API", "ウェブトランスポート API", "", "nocode")}} のインターフェイスで、クライアントとサーバー間でデータグラムを信頼性のない方法で転送するために使用できる双方向ストリームを表します。
受信データグラムの読み取りに使う {{domxref("ReadableStream")}}、送信データグラムの書き込みに使う {{domxref("WritableStream")}}、およびストリームに関するさまざまな設定と統計情報にもアクセスできます。

このインターフェイスには、{{domxref("WebTransport.datagrams")}} プロパティからアクセスします。

「信頼性がない」とは、データの伝送が保証されず、特定の順序で到着することも保証されないことを意味します。
これは状況によっては問題にならず、データをとても速く配信できます。
たとえば、各メッセージが直前に届いたメッセージを置き換えるようなゲーム状態の定期更新では、順序は重要ではありません。

{{InheritanceDiagram}}

## インスタンスプロパティ

- {{domxref("WebTransportDatagramDuplexStream.incomingHighWaterMark", "incomingHighWaterMark")}} {{deprecated_inline}} {{non-standard_inline}}
  - : {{domxref("WebTransportDatagramDuplexStream.readable", "readable")}} ストリームから読み取られるのを待つ間、キューに入れることができる受信データグラムの最大数を表します。代わりに {{domxref("WebTransportDatagramDuplexStream.incomingMaxBufferedDatagrams", "incomingMaxBufferedDatagrams")}} を使用してください。
- {{domxref("WebTransportDatagramDuplexStream.incomingMaxAge", "incomingMaxAge")}}
  - : 受信データグラムの最大経過時間をミリ秒単位で取得または設定します。最大経過時間が設定されていない場合は `null` を返します。
- {{domxref("WebTransportDatagramDuplexStream.incomingMaxBufferedDatagrams", "incomingMaxBufferedDatagrams")}}
  - : {{domxref("WebTransportDatagramDuplexStream.readable", "readable")}} ストリームから読み取られるのを待つ間、キューに入れることができる受信データグラムの最大数を表します。
- {{domxref("WebTransportDatagramDuplexStream.maxDatagramSize", "maxDatagramSize")}} {{ReadOnlyInline}}
  - : {{domxref("WebTransportDatagramsWritable")}} または非推奨の {{domxref("WebTransportDatagramDuplexStream/writable", "writable")}} プロパティを使って送信できるデータグラムの最大許容サイズをバイト単位で返します。前者は {{domxref("WebTransportDatagramDuplexStream.createWritable", "createWritable()")}} で取得できます。
- {{domxref("WebTransportDatagramDuplexStream.outgoingHighWaterMark", "outgoingHighWaterMark")}} {{deprecated_inline}} {{non-standard_inline}}
  - : バックプレッシャーが適用される前に、送信のためにキューに入れることができる送信データグラムの最大数を表します。代わりに {{domxref("WebTransportDatagramDuplexStream.outgoingMaxBufferedDatagrams", "outgoingMaxBufferedDatagrams")}} を使用してください。
- {{domxref("WebTransportDatagramDuplexStream.outgoingMaxAge", "outgoingMaxAge")}}
  - : 送信データグラムの最大経過時間をミリ秒単位で取得または設定します。最大経過時間が設定されていない場合は `null` を返します。
- {{domxref("WebTransportDatagramDuplexStream.outgoingMaxBufferedDatagrams", "outgoingMaxBufferedDatagrams")}}
  - : それぞれの {{domxref("WebTransportDatagramsWritable")}} で、バックプレッシャーが適用される前に送信のためにキューに入れることができる送信データグラムの最大数を表します。
- {{domxref("WebTransportDatagramDuplexStream.readable", "readable")}} {{ReadOnlyInline}}
  - : ストリームから受信データグラムを読み取るために使用できる {{domxref("ReadableStream")}} インスタンスを返します。
- {{domxref("WebTransportDatagramDuplexStream.writable", "writable")}} {{ReadOnlyInline}} {{deprecated_inline}} {{non-standard_inline}}
  - : ストリームに送信データグラムを書き込むために使用できる {{domxref("WritableStream")}} インスタンスを返します。

## インスタンスメソッド

- {{domxref("WebTransportDatagramDuplexStream.createWritable", "createWritable()")}}
  - : ストリームに送信データグラムを書き込むために使用できる {{domxref("WebTransportDatagramsWritable")}} インスタンスを返します。

## 例

### 送信データグラムの書き込み

このコードでは、対応していれば {{domxref("WebTransportDatagramDuplexStream.createWritable", "createWritable()")}} メソッドを使って、トランスポートにデータを書き込める {{domxref("WebTransportDatagramsWritable")}} インスタンスを取得します。
対応していない場合は、代わりに非推奨かつ標準外の {{domxref("WebTransportDatagramDuplexStream/writable", "writable")}} プロパティを使います。このプロパティは {{domxref("WritableStream")}} オブジェクトを返し、ライターを使ってデータを書き込むことができます。

```js
const writableStream =
  typeof transport.datagrams.createWritable === "function"
    ? transport.datagrams.createWritable()
    : transport.datagrams.writable; // 非推奨かつ標準外

const writer = writableStream.getWriter();
const data1 = new Uint8Array([65, 66, 67]);
const data2 = new Uint8Array([68, 69, 70]);
await writer.ready;
writer.write(data1);
await writer.ready;
writer.write(data2);
```

### 受信データグラムの読み取り

{{domxref("WebTransportDatagramDuplexStream.readable", "readable")}} プロパティは、サーバーからデータを受信するために使用できる {{domxref("ReadableStream")}} オブジェクトを返します。

```js
async function readData() {
  const reader = transport.datagrams.readable.getReader();
  while (true) {
    const { value, done } = await reader.read();
    if (done) {
      break;
    }
    // value は Uint8Array
    console.log(value);
  }
}
```

また、指定したバッファーにデータグラムを読み込むには、[`datagramsReadableType`](/ja/docs/Web/API/WebTransport/WebTransport#datagramsreadabletype) オプションに `bytes` を設定してトランスポートを構築し、{{domxref("ReadableStreamBYOBReader")}} を使ってストリームを読み取ります。
{{domxref("WebTransport()")}} コンストラクターの記事にある[BYOB リーダーを使ったデータグラムの読み取り例](/ja/docs/Web/API/WebTransport/WebTransport#byob_リーダーでデータグラムを読み取る)を参照してください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Using WebTransport](https://developer.chrome.com/docs/capabilities/web-apis/webtransport)<sup>(英語)</sup>
- {{domxref("WebSockets API", "WebSockets API", "", "nocode")}}
- {{domxref("Streams API", "ストリーム API", "", "nocode")}}
- [WebTransport over HTTP/3](https://datatracker.ietf.org/doc/html/draft-ietf-webtrans-http3/)<sup>(英語)</sup>

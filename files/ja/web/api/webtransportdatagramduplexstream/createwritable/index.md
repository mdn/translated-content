---
title: "WebTransportDatagramDuplexStream: createWritable() メソッド"
short-title: createWritable()
slug: Web/API/WebTransportDatagramDuplexStream/createWritable
l10n:
  sourceCommit: c4ced66f871dd67ff683526ecc38e9eb7ebb5c9a
---

{{APIRef("WebTransport API")}}{{SecureContext_Header}} {{AvailableInWorkers}}

**`createWritable()`** は {{domxref("WebTransportDatagramDuplexStream")}} インターフェイスのメソッドで、送信データグラムをトランスポートに書き込むために使用できる {{domxref("WebTransportDatagramsWritable")}} インスタンスを返します。

対応している場合は、非推奨の {{domxref("WebTransportDatagramDuplexStream.writable", "writable")}} プロパティの代わりにこのメソッドを使用してください。

## 構文

```js-nolint
createWritable()
createWritable(options)
```

### 引数

- `options` {{optional_inline}}
  - : 次のプロパティを持つことがあるオブジェクトです。
    - `sendGroup` {{optional_inline}}
      - : 返されるストリームのデータグラムを `sendOrder` による優先度制御でまとめる {{domxref("WebTransportSendGroup")}} です。デフォルトのグループに属する場合は `null` です。
        デフォルト値は `null` です。
    - `sendOrder` {{optional_inline}}
      - : 返されるストリームのデータグラムの送信優先度を指定する整数値です。
        ストリームの `sendGroup` 内では、優先度の高いストリームやデータグラムのキュー内のバイト列が、優先度の低いストリームやデータグラムのバイト列より先に送信されます。
        デフォルト値は `0` です。

### 返値

{{domxref("WebTransportDatagramsWritable")}} オブジェクトで、{{domxref("WritableStream")}} を拡張しています。

### 例外

- `InvalidStateError` {{domxref("DOMException")}}
  - : トランスポートの状態が `"closed"` または `"failed"` の場合に発生します。
- {{jsxref("TypeError")}}
  - : `sendGroup` が指定されていて（`null` 以外）、異なる `WebTransport` に関連付けられている場合に発生します。

## 解説

**`createWritable()`** メソッドは、送信データグラムを書き込むための {{domxref("WebTransportDatagramsWritable")}} インスタンスを作成する際に使用します。

このメソッドでは、このストリームが属するストリームとデータグラムのグループを定義する `sendGroup` と、そのグループ内でこのストリームの相対的な優先度を設定する `sendOrder` を指定できます。
同じグループ内では、優先度の高いストリームやデータグラムのキュー内のバイト列が、優先度の低いストリームやデータグラムのバイト列より先に送信されます。
帯域幅の割り当てでは、異なるグループは同等に扱われることが想定されています。ただし、グループ間の帯域幅の正確な分配方法は実装定義です。

この伝送方式は信頼性がありません。優先順位を定義できても、すべてのデータグラムが送信されることや、特定の順序で到着することは保証されません。

## 例

### 基本的な使い方

このコードでは、`createWritable()` メソッドを使って `WebTransportDatagramsWritable` を取得し、データを送信する方法を示します。

まず、ストリームの作成処理をまとめる関数を定義します。
この関数は最初に `WebTransport` を構築し、`createWritable()` を使って書き込み可能なストリームを作成します。
`createWritable()` はすべてのブラウザーで対応されているわけではないため、対応していない場合は、代わりに {{domxref("WebTransportDatagramDuplexStream.writable", "writable")}} プロパティを使って書き込み可能なストリームを作成します。

次に、`writable` の `getWriter()` を呼び出してライターを作成します。
データグラムの配信には信頼性がないため、キューに入った送信データグラムのうち、間に合わず送信されなかったものは破棄されます。
このため、基盤となるトランスポートがデータグラムを送信できる状態になってから書き込むよう、各書き込みの前にライターの {{domxref("WritableStreamDefaultWriter.ready", "ready")}} プロミスを待ちます。
また、`write()` が返すプロミスが拒否されると特定のデータグラムが送信されなかったことを意味するため、`write()` からのエラーも捕捉します。

```js
async function sendDatagrams(url, datagrams, writableOptions = {}) {
  const wt = new WebTransport(url);
  await wt.ready;
  const writable =
    typeof wt.datagrams.createWritable === "function"
      ? wt.datagrams.createWritable(writableOptions)
      : wt.datagrams.writable;
  const writer = writable.getWriter();
  for (const bytes of datagrams) {
    await writer.ready;
    writer.write(bytes).catch(() => {});
  }
}
```

次のコードは、デフォルトの送信グループで `sendOrder` に `1` を渡して上記のメソッドを使用する例です。

```js
const url = "https://example.com/webtransport";
const datagrams = [new Uint8Array([65, 66, 67]), new Uint8Array([68, 69, 70])];
await sendDatagrams(url, datagrams, { sendOrder: 1 });
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("Streams API", "ストリーム API", "", "nocode")}}
- [Using WebTransport](https://developer.chrome.com/docs/capabilities/web-apis/webtransport)<sup>(英語)</sup>

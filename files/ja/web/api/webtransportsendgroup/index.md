---
title: WebTransportSendGroup
slug: Web/API/WebTransportSendGroup
l10n:
  sourceCommit: c4ced66f871dd67ff683526ecc38e9eb7ebb5c9a
---

{{APIRef("WebTransport API")}}{{SecureContext_Header}} {{AvailableInWorkers}}

**`WebTransportSendGroup`** は {{domxref("WebTransport API", "ウェブトランスポート API", "", "nocode")}} のインターフェイスで、ストリームとデータグラムのグループを表します。このグループ内の相対的な送信優先度は、それぞれの `sendOrder` の値によって決まります。

`WebTransportSendGroup` は[移譲可能オブジェクト](/ja/docs/Web/API/Web_Workers_API/Transferable_objects)です。

{{InheritanceDiagram}}

## インスタンスメソッド

- {{domxref("WebTransportSendGroup.getStats", "getStats()")}}
  - : 現在このグループに関連付けられているすべての {{domxref("WebTransportSendStream")}} オブジェクトと {{domxref("WebTransportDatagramsWritable")}} オブジェクトの統計情報を集約したオブジェクトで解決する {{jsxref("Promise")}} を返します。

## 解説

異なるストリームのバイト列を送信する優先度が実装定義である {{domxref("WritableStream")}} インスタンスとは異なり、{{domxref("WebTransportDatagramsWritable")}} または {{domxref("WebTransportSendStream")}} では、同じ `sendGroup` 内の他のインスタンスに対するバイト列の送信優先度を設定できます。
送信グループは {{domxref("WebTransport.createSendGroup", "createSendGroup()")}} メソッドで作成し、相対的な優先度は `WebTransportDatagramsWritable` または `WebTransportSendStream` インスタンスの `sendOrder` プロパティで定義します。
帯域幅の割り当てでは、異なるグループは同等に扱われることが想定されています。ただし、グループ間の帯域幅の正確な分配方法は実装定義です。

`WebTransportSendGroup` は {{domxref("WebTransport")}} インターフェイスの `createSendGroup()` メソッドで作成します。
作成したグループは、次のいずれかの方法で `WebTransportDatagramsWritable` または `WebTransportSendStream` に関連付けることができます。

- オブジェクトの作成時に `sendGroup` オプションとして渡します。{{domxref("WebTransport.createUnidirectionalStream()")}}、{{domxref("WebTransport.createBidirectionalStream()")}}、{{domxref("WebTransportDatagramDuplexStream.createWritable()")}} を参照してください。
- オブジェクトの作成後に、その `sendGroup` プロパティに設定します。{{domxref("WebTransportSendStream.sendGroup")}} と {{domxref("WebTransportDatagramsWritable.sendGroup")}} を参照してください。

## 例

### 基本的な使い方

次の例では、送信グループを作成し、単方向ストリームと接続の送信用データグラムストリームを関連付け、それぞれに `sendOrder` を指定します。
両方が同じ `sendGroup` に属し、データグラムストリームの `sendOrder` のほうが大きいため、データグラムストリームのバイト列は単方向ストリームのバイト列より優先して送信されます。

```js
const sendGroup = transport.createSendGroup();

const stream = await transport.createUnidirectionalStream({
  sendGroup,
  sendOrder: 1,
});

const datagrams = transport.datagrams.createWritable({
  sendGroup,
  sendOrder: 2,
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Using WebTransport](https://developer.chrome.com/docs/capabilities/web-apis/webtransport)<sup>(英語)</sup>
- {{domxref("Streams API", "ストリーム API", "", "nocode")}}

---
title: "WebTransportDatagramsWritable: sendGroup プロパティ"
short-title: sendGroup
slug: Web/API/WebTransportDatagramsWritable/sendGroup
l10n:
  sourceCommit: c4ced66f871dd67ff683526ecc38e9eb7ebb5c9a
---

{{APIRef("WebTransport API")}}{{SecureContext_Header}} {{AvailableInWorkers}}

**`sendGroup`** は {{domxref("WebTransportDatagramsWritable")}} インターフェイスのプロパティで、この `WebTransportDatagramsWritable` が {{domxref("WebTransportDatagramsWritable.sendOrder", "sendOrder")}} による優先度制御のために属する {{domxref("WebTransportSendGroup")}} を表します。

同じグループ内では、`sendOrder` が大きく優先度の高いストリームやデータグラムのキュー内のバイト列が、優先度の低いもののバイト列より先に送信されます。
帯域幅の割り当てでは、異なるグループは同等に扱われることが想定されています。ただし、グループ間の帯域幅の正確な分配方法は実装定義です。

## 値

{{domxref("WebTransportSendGroup")}} オブジェクトです。デフォルトの送信グループを指定するには `null` を設定します。
デフォルト値は `null` です。

### 例外

- `InvalidStateError` {{domxref("DOMException")}}
  - : このストリームとは異なる {{domxref("WebTransport")}} オブジェクトに関連付けられた {{domxref("WebTransportSendGroup")}} が設定された場合に発生します。

## 例

### 基本的な使い方

次の例では、{{domxref("WebTransport.createSendGroup()")}} メソッドを使って送信グループを作成し、`sendOrder` の値とともにそれを使用して、同じグループ内の他のストリームやデータグラムに対する、このストリームに書き込むデータグラムの優先度を設定します。

```js
const sendGroup = transport.createSendGroup();

const writable = transport.datagrams.createWritable({
  sendGroup,
  sendOrder: 1,
});

console.log(writable.sendGroup === sendGroup); // true

const writer = writable.getWriter();
const data = new Uint8Array([65, 66, 67]);
await writer.ready;
writer.write(data).catch(() => {});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("Streams API", "ストリーム API", "", "nocode")}}
- [Using WebTransport](https://developer.chrome.com/docs/capabilities/web-apis/webtransport)<sup>(英語)</sup>

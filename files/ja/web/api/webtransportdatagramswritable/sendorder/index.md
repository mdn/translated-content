---
title: "WebTransportDatagramsWritable: sendOrder プロパティ"
short-title: sendOrder
slug: Web/API/WebTransportDatagramsWritable/sendOrder
l10n:
  sourceCommit: c4ced66f871dd67ff683526ecc38e9eb7ebb5c9a
---

{{APIRef("WebTransport API")}}{{SecureContext_Header}} {{AvailableInWorkers}}

**`sendOrder`** は {{domxref("WebTransportDatagramsWritable")}} インターフェイスのプロパティで、同じ {{domxref("WebTransportDatagramsWritable.sendGroup", "sendGroup")}} に属する他のストリームやデータグラムに対する、このストリームのデータグラムの優先度を整数値で表します。

同じ `sendGroup` 内では、`sendOrder` が大きく優先度の高いストリームやデータグラムのキュー内のバイト列が、優先度の低いもののバイト列より先に送信されます。
帯域幅の割り当てでは、異なるグループは同等に扱われることが想定されています。ただし、グループ間の帯域幅の正確な分配方法は実装定義です。

## 値

送信時におけるこのストリームのデータグラムの相対的な優先度を示す整数値です。
デフォルト値は `0` です。

## 例

### 基本的な使い方

次の例では、書き込み可能なストリームを作成するために {{domxref("WebTransportDatagramDuplexStream.createWritable", "createWritable()")}} を呼び出すときに `sendOrder` の初期値を設定し、ストリームから値を読み取り、その後変更する方法を示します。

```js
const writable = transport.datagrams.createWritable({
  sendOrder: 1, // 初期の sendOrder を設定
});

console.log(`Send order: ${writable.sendOrder}`); // Send order: 1

const writer = writable.getWriter();
const data = new Uint8Array([65, 66, 67]);
await writer.ready;
writer.write(data).catch(() => {});

// このストリームのデータグラムの優先度を上げる
writable.sendOrder = 2;
console.log(`Send order: ${writable.sendOrder}`); // Send order: 2
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("Streams API", "ストリーム API", "", "nocode")}}
- [Using WebTransport](https://developer.chrome.com/docs/capabilities/web-apis/webtransport)<sup>(英語)</sup>

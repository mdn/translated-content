---
title: "WebTransport: createSendGroup() メソッド"
short-title: createSendGroup()
slug: Web/API/WebTransport/createSendGroup
l10n:
  sourceCommit: c4ced66f871dd67ff683526ecc38e9eb7ebb5c9a
---

{{APIRef("WebTransport API")}}{{SecureContext_Header}} {{AvailableInWorkers}}

**`createSendGroup()`** は {{domxref("WebTransport")}} インターフェイスのメソッドで、{{domxref("WebTransportSendGroup")}} を作成して返します。

## 構文

```js-nolint
createSendGroup()
```

### 引数

なし。

### 返値

{{domxref("WebTransportSendGroup")}} オブジェクトです。

### 例外

- `InvalidStateError` {{domxref("DOMException")}}
  - : トランスポートの状態が `"closed"` または `"failed"` の場合に発生します。

## 解説

**`createSendGroup()`** メソッドは、呼び出された `WebTransport` オブジェクトに関連付けられた新しい `WebTransportSendGroup` を作成します。

`WebTransportSendGroup` オブジェクトは、同じ `WebTransport` 上で作成されたストリームやデータグラムをグループ化し、キューに入ったバイト列を送信する際の相対的な優先度を制御するために使用します。
同じグループ内では、優先度の高いストリームやデータグラムのバイト列が、優先度の低いストリームやデータグラムのバイト列より先に送信されます。

返される `WebTransportSendGroup` は、初期状態ではどのストリームやデータグラムにも関連付けられていません。
次の 2 通りの方法で、{{domxref("WebTransportDatagramsWritable")}} オブジェクトまたは {{domxref("WebTransportSendStream")}} オブジェクトに関連付けることができます。

- オブジェクトの作成時に `sendGroup` オプションとして渡します。{{domxref("WebTransport.createUnidirectionalStream()")}}、{{domxref("WebTransport.createBidirectionalStream()")}}、{{domxref("WebTransportDatagramDuplexStream.createWritable()")}} を参照してください。
- オブジェクトの作成後に、その `sendGroup` プロパティに設定します。{{domxref("WebTransportSendStream.sendGroup")}} と {{domxref("WebTransportDatagramsWritable.sendGroup")}} を参照してください。

帯域幅の割り当てでは、異なるグループは同等に扱われることが想定されています。ただし、グループ間の帯域幅の正確な分配方法は実装定義です。

## 例

### 基本的な使い方

この例では、送信グループを作成し、単方向ストリームと接続の送信用データグラムストリームを関連付けます。それぞれに相対的な優先度を定義する `sendOrder` を指定します。

```js
const sendGroup = transport.createSendGroup();

const stream = await transport.createUnidirectionalStream({
  sendGroup,
  sendOrder: 1,
});

// sendOrder が高いと、このストリームのキュー内のバイト列を先に送信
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

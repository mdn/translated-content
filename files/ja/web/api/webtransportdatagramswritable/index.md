---
title: WebTransportDatagramsWritable
slug: Web/API/WebTransportDatagramsWritable
l10n:
  sourceCommit: c4ced66f871dd67ff683526ecc38e9eb7ebb5c9a
---

{{APIRef("WebTransport API")}}{{SecureContext_Header}} {{AvailableInWorkers}}

**`WebTransportDatagramsWritable`** は {{domxref("WebTransport API", "ウェブトランスポート API", "", "nocode")}} のインターフェイスで、{{domxref("WebTransport")}} 接続への送信データグラムの書き込みに特化した {{domxref("WritableStream")}} です。

`WebTransportDatagramsWritable` は[移譲可能オブジェクト](/ja/docs/Web/API/Web_Workers_API/Transferable_objects)です。

{{InheritanceDiagram}}

## インスタンスプロパティ

_親である {{domxref("WritableStream")}} から継承したプロパティもあります。_

- {{domxref("WebTransportDatagramsWritable.sendGroup")}}
  - : ストリームのデータグラムを `sendOrder` による優先度制御のためにまとめる {{domxref("WebTransportSendGroup")}} を取得または設定します。
- {{domxref("WebTransportDatagramsWritable.sendOrder")}}
  - : 同じ `sendGroup` に属する他のストリームやデータグラムに対する、このストリームの優先度を示す整数値を取得または設定します。

## インスタンスメソッド

_親である {{domxref("WritableStream")}} から継承したメソッドもあります。_

## 解説

標準の `WritableStream` の機能に加えて、`WebTransportDatagramsWritable` インターフェイスには、このストリームが属するストリームやデータグラムのグループを示す `sendGroup` プロパティと、そのグループ内でのこのストリームの相対的な優先度を示す `sendOrder` プロパティがあります。
同じグループ内では、優先度の高いストリームやデータグラムのキュー内のバイト列が、優先度の低いストリームやデータグラムのバイト列より先に送信されます。
帯域幅の割り当てでは、異なるグループは同等に扱われることが想定されています。ただし、グループ間の帯域幅の正確な分配方法は実装定義です。

この型のオブジェクトを直接構築することはできません。
代わりに、{{domxref("WebTransport")}} の {{domxref("WebTransport.datagrams")}} プロパティからアクセスできる {{domxref("WebTransportDatagramDuplexStream")}} の {{domxref("WebTransportDatagramDuplexStream.createWritable", "createWritable()")}} メソッドがインスタンスを返します。

データグラムの伝送は信頼性がありません。優先順位を定義できても、すべてのデータグラムが送信されることや、特定の順序で到着することは保証されません。

## 例

`WebTransportDatagramsWritable` を作成して送信データグラムを書き込む例については、{{domxref("WebTransportDatagramDuplexStream.createWritable", "createWritable()")}} を参照してください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("Streams API", "ストリーム API", "", "nocode")}}
- [Using WebTransport](https://developer.chrome.com/docs/capabilities/web-apis/webtransport)<sup>(英語)</sup>

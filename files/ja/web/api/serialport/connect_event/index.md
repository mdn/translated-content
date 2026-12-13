---
title: "SerialPort: connect イベント"
short-title: connect
slug: Web/API/SerialPort/connect_event
l10n:
  sourceCommit: 60898650ee472d10cc15cb91c982fede0d0c5e34
---

{{APIRef("Web Serial API")}}{{SecureContext_Header}}{{AvailableInWorkers("window_and_dedicated")}}

**`connect`** は {{domxref("SerialPort")}} インターフェイスのイベントで、ポートが機器に接続したときに発生します。

## 構文

{{domxref("EventTarget/addEventListener", "addEventListener()")}} でこのイベント名を使用します。

```js-nolint
addEventListener("connect", (event) => { })
```

または、このインターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#onevent_プロパティの使用)に代入します。

```js-nolint
onconnect = (event) => { }
```

## 型

汎用の {{domxref("Event")}} です。

## 解説

より具体的には、ポートが機器に**論理的に接続**されたときに、`connect` イベントが発生します。
これは、{{domxref("Serial.requestPort()")}} を呼び出した後、ユーザーが機器に接続されたポートへのアクセスをサイトに許可したときに発生します。

- 有線シリアルポートの場合、例えば USB 経由でポートが機器に物理的に接続されたときに発生します。
- 無線シリアルポート（例: Bluetooth RFCOMM）の場合、例えば Bluetooth L2CAP チャネル経由で、ポートが機器への 1 つ以上のアクティブな接続を確立したときに発生します。

### バブリング

このイベントは、このインターフェイスを返した {{domxref("Serial")}} インスタンスまでバブリングします。
`event.target` プロパティは、バブリングしている {{domxref("SerialPort")}} オブジェクトを指します。

詳しくは、[イベントのバブリング](/ja/docs/Learn_web_development/Core/Scripting/Event_bubbling)を参照してください。

## 例

### 特定のポートが接続された時通知する

{{domxref("Serial.requestPort()")}} メソッドは、ユーザーが選択した {{domxref("SerialPort")}} で解決する {{jsxref("Promise")}} を返します。

```js
// ユーザーにシリアルポートを選んでもらう
const port = await navigator.serial.requestPort();

port.addEventListener("connect", (event) => {
  // 選択されたポートが接続されたら通知する
});
```

### 新しく接続された任意のポートを監視する

`connect` イベントは {{domxref("Serial")}} オブジェクトに伝搬し、ここで新しく接続された任意のポートを監視することができます。

```js
navigator.serial.addEventListener("connect", (event) => {
  // 新しいポートが利用可能になったら通知する
  // 新しいポートを参照するには、`event.target` を使う
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("SerialPort.disconnect_event", "disconnect")}} イベント

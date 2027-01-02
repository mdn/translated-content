---
title: "SerialPort: disconnect イベント"
short-title: disconnect
slug: Web/API/SerialPort/disconnect_event
l10n:
  sourceCommit: 60898650ee472d10cc15cb91c982fede0d0c5e34
---

{{APIRef("Web Serial API")}}{{SecureContext_Header}}{{AvailableInWorkers("window_and_dedicated")}}

**`disconnect`** は {{domxref("SerialPort")}} インターフェイスのイベントで、ポートが機器から切断されたときに発生します。

## 構文

{{domxref("EventTarget/addEventListener", "addEventListener()")}} でこのイベント名を使用します。

```js-nolint
addEventListener("disconnect", (event) => { })
```

または、このインターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#onevent_プロパティの使用)に代入します。

```js-nolint
ondisconnect = (event) => { }
```

## 型

汎用の {{domxref("Event")}} です。

## 解説

`disconnect` イベントは、機器へ[論理的に接続](/ja/docs/Web/API/SerialPort/connect_event#解説)されていたポートが、機器との接続を失ったときに発生します。

### バブリング

このイベントは、このインターフェイスを返した {{domxref("Serial")}} インスタンスまでバブリングします。
`event.target` プロパティは、バブリングしている {{domxref("SerialPort")}} オブジェクトを指します。

詳しくは、[イベントのバブリング](/ja/docs/Learn_web_development/Core/Scripting/Event_bubbling)を参照してください。

## 例

### 特定のポートが切断されたときに通知する

ここでは、特定の {{domxref("SerialPort")}} オブジェクトにイベントリスナーを登録します。

```js
port.addEventListener("disconnect", (event) => {
  // このポートが利用不可能になったことを通知する
});
```

### 利用できなくなったポートを監視する

`disconnect` イベントは {{domxref("Serial")}} オブジェクトまでバブリングするため、利用できなくなったポートを監視できます。

```js
navigator.serial.addEventListener("disconnect", (event) => {
  // ポートが利用できなくなったことを通知
  // 利用できなくなったポートを参照するには event.target を使用
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("SerialPort.connect_event", "connect")}} イベント

---
title: "SerialPort: getInfo() メソッド"
short-title: getInfo()
slug: Web/API/SerialPort/getInfo
l10n:
  sourceCommit: 6fe7a18b80e55d9d25dcc16dfb010eec09460bb8
---

{{APIRef("Web Serial API")}}{{SecureContext_Header}}{{AvailableInWorkers("window_and_dedicated")}}

**`getInfo()`** は {{domxref("SerialPort")}} インターフェイスのメソッドで、ポート経由で利用できる機器を識別する情報を含むオブジェクトを返します。

## 構文

```js-nolint
getInfo()
```

### 引数

なし。

### 返値

次のプロパティを含むオブジェクトです。

- `usbVendorId`
  - : ポートが USB 機器の一部である場合、このプロパティは機器の製造元を識別する正の整数です。そうでない場合は `undefined` です。
- `usbProductId`
  - : ポートが USB 機器の一部である場合、このプロパティは USB 機器を識別する正の整数です。そうでない場合は `undefined` です。
- `bluetoothServiceClassId` {{experimental_inline}}
  - : ポートが Bluetooth RFCOMM サービスである場合、このプロパティは機器の Bluetooth サービスクラス ID を表す正の整数または文字列です。そうでない場合は `undefined` です。

## 例

### 選択した機器から情報を取得する

このコード例では、`<button>` 要素が押されたときに {{domxref("Serial.requestPort()")}} メソッドを呼び出します。
`requestPort()` にフィルターを渡し、Arduino Uno の USB 機器に絞り込みます。
ポートを要求した後、`getInfo()` を呼び出して機器の `usbProductId` と `usbVendorId` を取得します。

```html
<button id="connect">接続</button>
```

```js
const connectBtn = document.getElementById("connect");

// Arduino Uno の USB ベンダー ID とプロダクト ID で機器を絞り込む
const filters = [
  { usbVendorId: 0x2341, usbProductId: 0x0043 },
  { usbVendorId: 0x2341, usbProductId: 0x0001 },
];

connectBtn.addEventListener("click", async () => {
  try {
    // ユーザーに Arduino Uno 機器の選択を求める
    const port = await navigator.serial.requestPort({ filters });

    // 機器の識別情報を取得
    const { usbProductId, usbVendorId } = port.getInfo();
  } catch (e) {
    // ユーザーが機器を選択しなかった場合
  }
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

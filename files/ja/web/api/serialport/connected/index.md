---
title: "SerialPort: connected プロパティ"
short-title: connected
slug: Web/API/SerialPort/connected
l10n:
  sourceCommit: dcef271d72ac6af79454379af98cdb670c417eb5
---

{{APIRef("Web Serial API")}}{{SecureContext_Header}}{{AvailableInWorkers("window_and_dedicated")}}

**`connected`** は {{domxref("SerialPort")}} インターフェイスの読み取り専用プロパティで、ポートが[論理的に接続](/ja/docs/Web/API/SerialPort/connect_event#解説)されているかどうかを示す論理値を返します。

## 値

ポートが論理的に接続されている場合は `true`、そうでない場合は `false` となる論理値です。

## 解説

無線機器がホスト端末の通信範囲外に出ると、ウェブアプリが開いた無線シリアルポートは、論理的には接続されたままでも自動的に閉じます。このような場合、ウェブアプリは {{domxref("SerialPort.open()")}} を使ってポートを再度開くことができます。

一方、無線機器が意図的に切断された場合（例えば、ユーザーがオペレーティングシステムのコントロールパネルで切断を選択した場合）、ウェブアプリは無線機器への再接続を防ぐため、ポートを再度開くことを避けてください。

次のコードは、`connected` プロパティを使ってこの 2 つのケースを区別する方法を示します。

```js
const ports = await navigator.serial.getPorts();
for (const port of ports) {
  if (port.connected) {
    // ポートは論理的に接続されている
    // ポートを自動的に再度開く
    await port.open({ baudRate: 9600 });
  } else {
    // ポートは論理的に接続されていない。この場合は
    // Bluetooth 機器が利用可能かユーザーに確認し、
    // 必要に応じてポートを開けるよう「接続」ボタンを表示
  }
}
```

## 例

### ポート接続時のログ記録

次のコードは、ユーザーが {{htmlelement("button")}} を押したときに {{domxref("Serial.requestPort()")}} を呼び出し、接続するシリアルポートを選択するよう促します。その後、接続状態を示すメッセージをコンソールに記録します。

```js
requestPortButton.addEventListener("click", async () => {
  const port = await navigator.serial.requestPort();
  console.log(`Requested serial port. Connected: ${port.connected}`);
});
```

### 接続時と切断時の接続状態を記録する

{{domxref("SerialPort.connect_event", "connect")}} イベントと {{domxref("SerialPort.disconnect_event", "disconnect")}} イベントが発生したときの接続状態を記録するには、次のコードを使用します。

```js
navigator.serial.addEventListener("connect", ({ target: port }) => {
  console.log(`Connect event fired. Connected: ${port.connected}`);
});

navigator.serial.addEventListener("disconnect", ({ target: port }) => {
  console.log(`Disconnect event fired. Connected: ${port.connected}`);
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

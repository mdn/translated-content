---
title: "SerialPort: getSignals() メソッド"
short-title: getSignals()
slug: Web/API/SerialPort/getSignals
l10n:
  sourceCommit: 6fe7a18b80e55d9d25dcc16dfb010eec09460bb8
---

{{APIRef("Web Serial API")}}{{SecureContext_Header}}{{AvailableInWorkers("window_and_dedicated")}}

**`getSignals()`** は {{domxref("SerialPort")}} インターフェイスのメソッドで、ポートの制御信号の現在の状態を含むオブジェクトで解決する {{jsxref("Promise")}} を返します。

## 構文

```js-nolint
getSignals()
```

### 引数

なし。

### 返値

以下のメンバーが入ったオブジェクトで解決する {{jsxref("Promise")}} を返します。

- `clearToSend`
  - : シリアル接続の相手側にデータを送信してよいことを示す論理値です。
- `dataCarrierDetect`
  - : シリアル接続での通信に必要な制御信号を切り替える論理値です。
- `dataSetReady`
  - : 機器がデータを送受信できる状態かどうかを示す論理値です。
- `ringIndicator`
  - : シリアル接続を通じて呼出信号を送信すべきかを示す論理値です。

### 例外

返された `Promise` は、次の例外のいずれかで拒否されます。

- `InvalidStateError` {{domxref("DOMException")}}
  - : ポートが開いていないときに `getSignals()` が呼び出された場合に発生します。まず {{domxref("SerialPort.open()")}} を呼び出してポートを開いてください。
- `NetworkError` {{domxref("DOMException")}}
  - : 機器から信号を読み取れなかった場合に発生します。

## 例

### 機器がデータを送受信できる状態かどうかを確認する

次の例では、開いているポートから制御信号を読み取り、接続された機器が通信できる状態かどうかを判断するために、`dataSetReady` プロパティを確認します。

```js
const signals = await port.getSignals();
console.log(`Device ready: ${signals.dataSetReady}`);
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

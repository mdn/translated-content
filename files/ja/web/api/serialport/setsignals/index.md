---
title: "SerialPort: setSignals() メソッド"
short-title: setSignals()
slug: Web/API/SerialPort/setSignals
l10n:
  sourceCommit: 6fe7a18b80e55d9d25dcc16dfb010eec09460bb8
---

{{APIRef("Web Serial API")}}{{SecureContext_Header}}{{AvailableInWorkers("window_and_dedicated")}}

**`setSignals()`** は {{domxref("SerialPort")}} インターフェイスのメソッドで、ポートの制御信号を設定し、それらの設定が完了すると解決する {{jsxref("Promise")}} を返します。

## 構文

```js-nolint
setSignals()
setSignals(options)
```

### 引数

- `options` {{Optional_Inline}}
  - : 以下の値のうち任意のものが入ったオブジェクトです。
    - `dataTerminalReady`
      - : シリアルポートの DTR 信号（データ端末レディ）を、`true` の場合はアサートし、`false` の場合はデアサートするようオペレーティングシステムに指示するための論理値です。
    - `requestToSend`
      - : シリアルポートの RTS 信号（送信要求）を、`true` の場合はアサートし、`false` の場合はデアサートするようオペレーティングシステムに指示するための論理値です。
    - `break`
      - : シリアルポートのブレーク信号を、`true` の場合はアサートし、`false` の場合はデアサートするようオペレーティングシステムに指示するための論理値です。

### 返値

{{jsxref("Promise")}} を返します。

### 例外

返された `Promise` は、次の例外のいずれかで拒否されます。

- `InvalidStateError` {{domxref("DOMException")}}
  - : ポートが開いていないときに `setSignals()` が呼び出された場合に発生します。まず {{domxref("SerialPort.open()")}} を呼び出してポートを開いてください。
- `NetworkError` {{domxref("DOMException")}}
  - : 機器に信号を設定できなかった場合に発生します。

## 例

### データ端末レディ信号をアサートする

次の例は、接続が確立されたときに DTR 信号をアサートします。

```js
await port.open({ baudRate: 9600 });
await port.setSignals({ dataTerminalReady: true });
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

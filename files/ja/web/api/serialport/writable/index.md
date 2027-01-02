---
title: "SerialPort: writable プロパティ"
short-title: writable
slug: Web/API/SerialPort/writable
l10n:
  sourceCommit: 6fe7a18b80e55d9d25dcc16dfb010eec09460bb8
---

{{APIRef("Web Serial API")}}{{SecureContext_Header}}{{AvailableInWorkers("window_and_dedicated")}}

**`writable`** は {{domxref("SerialPort")}} インターフェイスの読み取り専用プロパティで、ポートに接続された機器にデータを送信するための {{domxref("WritableStream")}} を返します。
このストリームに書き込むチャンクは、{{jsxref("ArrayBuffer")}}、{{jsxref("TypedArray")}}、{{jsxref("DataView")}} のいずれかのインスタンスでなければなりません。このプロパティは、ポートが開いていて致命的なエラーが発生していない間は `null` になりません。

## 値

{{domxref("WritableStream")}} です。

## 例

### ポートに文字列を書き込む

次の例は、ポートに文字列を書き込む方法を示します。
送信前に、{{domxref("TextEncoder")}} が文字列を `Uint8Array` に変換します。

```js
const encoder = new TextEncoder();
const writer = port.writable.getWriter();
await writer.write(encoder.encode("PING"));
writer.releaseLock();
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

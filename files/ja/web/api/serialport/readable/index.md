---
title: "SerialPort: readable プロパティ"
short-title: readable
slug: Web/API/SerialPort/readable
l10n:
  sourceCommit: 6fe7a18b80e55d9d25dcc16dfb010eec09460bb8
---

{{APIRef("Web Serial API")}}{{SecureContext_Header}}{{AvailableInWorkers("window_and_dedicated")}}

**`readable`** は {{domxref("SerialPort")}} インターフェイスの読み取り専用プロパティで、ポートに接続された機器からデータを受信するための {{domxref("ReadableStream")}} を返します。このストリームから読み取られるチャンクは、{{jsxref("Uint8Array")}} のインスタンスです。ポートが開いていて、致命的なエラーが発生していない間は、このプロパティは `null` になりません。

## 値

{{domxref("ReadableStream")}} です。

## 例

この例は、ポートからデータを受信する方法を示します。外側のループは致命的なエラーが発生して `readable` が `null` になるまで新しい `reader` を生成し続けることで、致命的でないエラーを処理します。

```js
while (port.readable) {
  const reader = port.readable.getReader();
  try {
    while (true) {
      const { value, done } = await reader.read();
      if (done) {
        // |reader| がキャンセルされました。
        break;
      }
      // |value| について何かをする
    }
  } catch (error) {
    // |error| を処理する
  } finally {
    reader.releaseLock();
  }
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

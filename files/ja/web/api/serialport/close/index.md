---
title: "SerialPort: close() メソッド"
short-title: close()
slug: Web/API/SerialPort/close
l10n:
  sourceCommit: 6fe7a18b80e55d9d25dcc16dfb010eec09460bb8
---

{{APIRef("Web Serial API")}}{{SecureContext_Header}}{{AvailableInWorkers("window_and_dedicated")}}

**`close()`** は {{domxref("SerialPort")}} インターフェイスのメソッドで、ポートが閉じると解決する {{jsxref("Promise")}} を返します。

## 構文

```js-nolint
close()
```

### 引数

なし。

### 返値

{{jsxref("Promise")}} を返します。

## 解説

以前にロックされていた {{domxref("SerialPort.readable")}} と {{domxref("SerialPort.writable")}} のロックが解除されていれば、`close()` はシリアルポートを閉じます。つまり、それぞれのリーダーとライターに対して `releaseLock()` メソッドが呼び出されている必要があります。

ただし、ループを使ってシリアル機器からデータを連続して読み取る場合、関連する[読み取り可能なストリーム](/ja/docs/Web/API/ReadableStream)は、[リーダー](/ja/docs/Web/API/ReadableStreamDefaultReader)でエラーが発生するまで常にロックされます。
この場合、[`reader.cancel()`](/ja/docs/Web/API/ReadableStreamDefaultReader/cancel) を呼び出すと、[`reader.read()`](/ja/docs/Web/API/ReadableStreamDefaultReader/read) は `{ value: undefined, done: true }` で直ちに解決し、ループ内で [`reader.releaseLock()`](/ja/docs/Web/API/ReadableStreamDefaultReader/releaseLock) を呼び出せるようになります。

変換ストリームを使用する場合、シリアルポートを閉じるのはより複雑です。詳しくは、[シリアルポートを閉じる](https://developer.chrome.com/docs/capabilities/serial#close-port)を参照してください。

## 例

### ストリームの読み取りを終了した後にポートを閉じる

次の例は、ストリームからデータを連続して読み取り、読み取りを終了した後でポートを閉じる方法を示します。
読み取りを停止するタイミングは、`keepReading` フラグで制御します。
ボタンをクリックすると、`keepReading` に `false` が代入され、リーダーがキャンセルされます。これにより、`reader.read()` が直ちに解決するため、ループ内でロックを解除して `close()` を呼び出せます。

```js
// 変換ストリームを使わない場合。

let keepReading = true;
let reader;

async function readUntilClosed() {
  while (port.readable && keepReading) {
    reader = port.readable.getReader();
    try {
      while (true) {
        const { value, done } = await reader.read();
        if (done) {
          // reader.cancel() が呼び出された。
          break;
        }
        // value は Uint8Array のインスタンス。
        console.log(value);
      }
    } catch (error) {
      // エラーを処理...
    } finally {
      // 後でシリアルポートを閉じられるようにする。
      reader.releaseLock();
    }
  }

  await port.close();
}

const closedPromise = readUntilClosed();

document.querySelector("button").addEventListener("click", async () => {
  // ユーザーがシリアルポートを閉じるボタンをクリック。
  keepReading = false;
  // reader.read() を直ちに解決させ、
  // 上のループ内で reader.releaseLock() を呼び出す。
  reader.cancel();
  await closedPromise;
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

---
title: SerialPort
slug: Web/API/SerialPort
l10n:
  sourceCommit: 6fe7a18b80e55d9d25dcc16dfb010eec09460bb8
---

{{APIRef("Web Serial API")}}{{SecureContext_Header}}{{AvailableInWorkers("window_and_dedicated")}}

`SerialPort` は[ウェブシリアル API](/ja/docs/Web/API/Web_Serial_API) のインターフェイスで、ホスト端末のシリアルポートへのアクセスを提供します。

{{InheritanceDiagram}}

## コンストラクター

このインターフェイスのインスタンスは {{domxref("Serial")}} インターフェイスのメソッドを呼ぶことにより得られるので、このインターフェイス自身のコンストラクターはありません。

## インスタンスプロパティ

- {{domxref("SerialPort.connected")}} {{ReadOnlyInline}}
  - : ポートが機器に論理的に接続されているかどうかを示す論理値を返します。
- {{domxref("SerialPort.readable")}} {{ReadOnlyInline}}
  - : ポートに接続された機器からデータを受信するための {{domxref("ReadableStream")}} を返します。
- {{domxref("SerialPort.writable")}} {{ReadOnlyInline}}
  - : ポートに接続された機器にデータを送信するための {{domxref("WritableStream")}} を返します。

## インスタンスメソッド

- {{domxref("SerialPort.forget()")}}
  - : シリアルポートへのアクセス権が取り消されたときに解決する {{jsxref("Promise")}} を返します。このメソッドを呼び出すと、機器を「忘れた」状態にし、以前に設定された権限をリセットします。そのため、呼び出し元のサイトはポートと通信できなくなります。
- {{domxref("SerialPort.getInfo()")}}
  - : ポート経由で利用できる機器の識別情報を含むオブジェクトを返します。
- {{domxref("SerialPort.open()")}}
  - : ポートを開く処理が完了したら解決する {{jsxref("Promise")}} を返します。デフォルトでは、ポートは 8 ビットのデータ、1 ビットのストップビット、パリティチェックなしで開かれます。
- {{domxref("SerialPort.setSignals()")}}
  - : ポートの制御信号を設定し、完了したら解決する {{jsxref("Promise")}} を返します。
- {{domxref("SerialPort.getSignals()")}}
  - : ポートの制御信号の現在の状態が入ったオブジェクトで解決する {{jsxref("Promise")}} を返します。
- {{domxref("SerialPort.close()")}}
  - : ポートを閉じる処理が完了したら解決する {{jsxref("Promise")}} を返します。

## イベント

- {{domxref("SerialPort.connect_event", "connect")}}
  - : ポートが機器に接続したときに発生します。
- {{domxref("SerialPort.disconnect_event", "disconnect")}}
  - : ポートが機器から切断されたときに発生します。

## 例

### ポートを開く

シリアルポートで通信を行う前に、ポートを開く必要があります。ポートを開くことで、サイトはデータがどのように送受信されるかを決めるために必要なパラメーターを設定できます。開発者は、適切なパラメーターを決めるために接続する機器のドキュメントを参照するべきです。

```js
await port.open({ baudRate: 9600 /* ボーレートを決める */ });
```

`open()` が返した `Promise` が解決したら、`readable` および `writable` プロパティにアクセスすることで、機器からデータを受信したり、ポートに接続された機器にデータを送信したりするための {{domxref("ReadableStream")}} および {{domxref("WritableStream")}} を得ることができます。

### ポートからデータを受信する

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

### ポートにデータを送信する

この例では、ポートに文字列を送信する方法を示します。送信前に、{{domxref("TextEncoder")}} により文字列を `Uint8Array` に変換します。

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

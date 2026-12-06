---
title: ウェブシリアル API
slug: Web/API/Web_Serial_API
l10n:
  sourceCommit: 4e4a3ff34969a282c700e7c2179eb04b41564d7a
---

{{DefaultAPISidebar("Web Serial API")}}{{SecureContext_Header}}{{AvailableInWorkers("window_and_dedicated")}}

**ウェブシリアル API** (Web Serial API) は、ウェブサイトがシリアル機器からデータを受信したり、シリアル機器にデータを送信したりする方法を提供します。対象は、シリアルポート経由で接続された機器のほか、シリアルポートをエミュレートする USB や Bluetooth の機器です。

## 概念と使用方法

ウェブシリアル API は、シリアルプロトコルで通信する機器への接続手段を提供します。
これには、USB や Bluetooth 経由で接続し、仮想シリアルポートをオペレーティングシステムに公開する USB および Bluetooth 機器が含まれます（USB CDC-ACM または Bluetooth SPP を介します）。

これらは、[WebUSB API](/ja/docs/Web/API/WebUSB_API) でアクセスする機器とは異なります。WebUSB API は、OS ドライバーが制御していない USB 機器への直接アクセスを提供します。また、USB HID クラスを使用する入力機器には、[WebHID API](/ja/docs/Web/API/WebHID_API) でアクセスできます。

シリアル機器の例には、三次元プリンターや ESP32 機器のほか、[BBC micro:bit ボード](https://microbit.org/) などのマイクロコントローラーがあります。

## インターフェイス

- {{domxref("Serial")}} {{Experimental_Inline}}
  - : ウェブページからシリアルポートを検出して接続するための属性やメソッドを提供します。
- {{domxref("SerialPort")}} {{Experimental_Inline}}
  - : ホスト端末上のシリアルポートへのアクセスを提供します。

## 他のインターフェイスの拡張

- {{domxref("Navigator.serial")}} {{ReadOnlyInline}} {{Experimental_Inline}}
  - : メインスレッドからウェブシリアル API にアクセスするためのエントリーポイントを表す {{domxref("Serial")}} オブジェクトを返します。
- {{domxref("WorkerNavigator.serial")}} {{ReadOnlyInline}} {{Experimental_Inline}}
  - : ワーカーからウェブシリアル API にアクセスするためのエントリーポイントを表す {{domxref("Serial")}} オブジェクトを返します。

## HTTP ヘッダー

- {{httpheader("Permissions-Policy")}} {{httpheader('Permissions-Policy/serial','serial')}} ディレクティブ
  - : シリアルポートに直接接続された機器、またはシリアルポートをエミュレートする USB や Bluetooth 機器と通信するために、現在の文書がウェブシリアル API を使用できるかどうかを制御します。

## 例

以下の例で、ウェブシリアル API が提供する機能のうちいくつかを示します。

### 利用可能なポートを調べる

この例では、利用可能なポートを調べ、ユーザーが他のポートへのアクセスを許可できるようにする方法を示します。

`connect` および `disconnect` イベントを使うと、機器がシステムに接続または切断されたときにサイトが反応できます。{{domxref("Serial.getPorts()","getPorts()")}} メソッドを呼び出すと、接続されているポートのうち、サイトがすでにアクセスできるものを確認できます。

接続されたポートの中にサイトがアクセスできるものがない場合、ユーザーが操作するまで待つ必要があります。
この例では、そのためにボタンの {{domxref("Element.click_event", "click")}} イベントハンドラーを使います。
{{domxref("Serial.requestPort()","requestPort()")}} に USB ベンダー ID を含むフィルターを渡し、ユーザーに提示する機器を特定の製造元が製造した USB 機器に絞り込みます。

```js
navigator.serial.addEventListener("connect", (e) => {
  // `e.target` に接続するか、利用可能なポートの一覧に追加
});

navigator.serial.addEventListener("disconnect", (e) => {
  // `e.target` を利用可能なポートの一覧から削除
});

navigator.serial.getPorts().then((ports) => {
  // ページ読み込み時に、`ports` で利用可能なポートの一覧を初期化
});

button.addEventListener("click", () => {
  const usbVendorId = 0xabcd;
  navigator.serial
    .requestPort({ filters: [{ usbVendorId }] })
    .then((port) => {
      // `port` に接続するか、利用可能なポートの一覧に追加
    })
    .catch((e) => {
      // ユーザーはポートを選択しなかった
    });
});
```

### ポートからデータを受信する

この例は、ポートからデータを受信する方法を示します。
外側のループは、致命的なエラーが発生して {{domxref("SerialPort.readable")}} が `null` になるまで新しい `reader` を生成し続けることで、致命的でないエラーを処理します。

```js
while (port.readable) {
  const reader = port.readable.getReader();
  try {
    while (true) {
      const { value, done } = await reader.read();
      if (done) {
        // |reader| がキャンセルされた
        break;
      }
      // |value| を処理
    }
  } catch (error) {
    // |error| を処理
  } finally {
    reader.releaseLock();
  }
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [シリアルポートに対して読み取り / 書き込みを行う](https://developer.chrome.com/docs/capabilities/serial)
- [Web Serial API のスタートガイド](https://codelabs.developers.google.com/codelabs/web-serial#0)

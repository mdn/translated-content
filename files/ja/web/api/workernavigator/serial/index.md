---
title: "WorkerNavigator: serial プロパティ"
short-title: serial
slug: Web/API/WorkerNavigator/serial
l10n:
  sourceCommit: 6fe7a18b80e55d9d25dcc16dfb010eec09460bb8
---

{{APIRef("Web Serial API")}}{{SecureContext_Header}}{{AvailableInWorkers("dedicated")}}

**`serial`** は {{domxref("WorkerNavigator")}} インターフェイスの読み取り専用プロパティで、{{domxref("Serial")}} オブジェクトを返します。このオブジェクトは、[ウェブシリアル API](/ja/docs/Web/API/Web_Serial_API) のワーカー向けエントリーポイントを表します。

常に同じ {{domxref("Serial")}} オブジェクトのインスタンスが返されます。

## 値

{{domxref("Serial")}} オブジェクトです。

## 例

### 利用可能なポートを一覧表示する

次の例では、`getPorts()` メソッドを使用して利用可能なポートの一覧を初期化します。

```js
navigator.serial.getPorts().then((ports) => {
  // 利用可能なポートの一覧を初期化
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [シリアルポートに対して読み取り / 書き込みを行う](https://developer.chrome.com/docs/capabilities/serial)
- [Web Serial API のスタートガイド](https://codelabs.developers.google.com/codelabs/web-serial#0)

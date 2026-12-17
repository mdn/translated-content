---
title: "SerialPort: forget() メソッド"
short-title: forget()
slug: Web/API/SerialPort/forget
l10n:
  sourceCommit: 6fe7a18b80e55d9d25dcc16dfb010eec09460bb8
---

{{APIRef("Web Serial API")}}{{SecureContext_Header}}{{AvailableInWorkers("window_and_dedicated")}}

**`forget()`** は {{domxref("SerialPort")}} インターフェイスのメソッドで、シリアルポートへのアクセス権が取り消されると解決する {{jsxref("Promise")}} を返します。

## 構文

```js-nolint
forget()
```

### 引数

なし。

### 返値

接続が取り消されると `undefined` で解決する {{jsxref("Promise")}} です。

## 解説

ウェブサイトは、保持する必要がなくなったシリアルポートへのアクセス許可を、`forget()` を呼び出して整理できます。
これを呼び出すと、その機器が忘れられ、以前に設定された許可がすべてリセットされるため、呼び出し元のサイトはポートと通信できなくなります。

たとえば、多くの機器が接続された共有コンピューターで使う教育用ウェブアプリケーションでは、ユーザーが許可したアクセス権が大量に蓄積すると、ユーザー体験が損なわれます。
アプリケーションは、ユーザーの機器が切断された後に `forget()` を呼び出し、セッションごとに許可を整理するべきです。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

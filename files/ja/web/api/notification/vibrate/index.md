---
title: "Notification: vibrate プロパティ"
short-title: vibrate
slug: Web/API/Notification/vibrate
l10n:
  sourceCommit: 85577061e99da7082b48263fa19f9b1ef4187eda
---

{{APIRef("Web Notifications")}}{{SecureContext_Header}} {{AvailableInWorkers}}{{non-standard_header}}

**`vibrate`** は {{domxref("Notification")}} インターフェイスの読み取り専用プロパティで、通知が発生したときに端末のバイブレーション機器が出力する[バイブレーションパターン](/ja/docs/Web/API/Vibration_API#vibration_patterns)を指定します。
これは {{domxref("Notification.Notification","Notification()")}} コンストラクターの `vibrate` オプションで指定します。

## 値

[バイブレーションパターン](/ja/docs/Web/API/Vibration_API#vibration_patterns)で、これは[バイブレーション API 仕様書](https://w3c.github.io/vibration/)で定義されているものです。

## 例

次のスニペットは、端末の振動も発生させる通知を作成します。
シンプルな `options` オブジェクトを生成し、`Notification()` コンストラクターを使用して通知を発生させます。

```js
const options = {
  body: "コードの提出に対して、新しいレビューコメントが 3 件追加されました。",
  vibrate: [200, 100, 200],
};

const n = new Notification("レビューに関する新しいアクティビティ", options);

console.log(n.vibrate); // [200,100,200] とログ出力されるはず
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [通知 API の使用](/ja/docs/Web/API/Notifications_API/Using_the_Notifications_API)

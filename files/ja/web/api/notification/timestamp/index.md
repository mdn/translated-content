---
title: "Notification: timestamp プロパティ"
short-title: timestamp
slug: Web/API/Notification/timestamp
l10n:
  sourceCommit: e4c0939929e1b3e1fa3fd3da82b827fca3ed4c79
---

{{APIRef("Web Notifications")}}{{SecureContext_Header}}{{SeeCompatTable}} {{AvailableInWorkers}}

**`timestamp`** は {{domxref("Notification")}} インターフェイスの読み取り専用プロパティで、{{domxref("Notification.Notification","Notification()")}} コンストラクターの `timestamp` オプションで指定された数値を返します。

通知のタイムスタンプは、 UTC の 1970 年 1 月 1 日 0 時 0 分 0 秒からの経過ミリ秒数で、通知が作成された時刻、または通知に関連づけたい任意のタイムスタンプを表します。
例えば、予定されている会議のタイムスタンプは未来に設定されることがあり、一方、見逃したメッセージのタイムスタンプは過去に設定されることがあります。

## 値

ミリ秒単位の {{glossary("Unix time", "Unix 時刻")}}で表したタイムスタンプの数値です。

## 例

次のスニペットは通知を発行します。単純な `options` オブジェクトが生成され、通知が `Notification()` コンストラクターを使用して発行されます。

```js
const dts = Math.floor(Date.now());

const options = {
  body: "コードの提出に対して、新しいレビューコメントが 3 件追加されました。",
  timestamp: dts,
};

const n = new Notification("レビューに関する新しいアクティビティ", options);

console.log(n.timestamp); // タイムスタンプをログ出力
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [通知 API の使用](/ja/docs/Web/API/Notifications_API/Using_the_Notifications_API)

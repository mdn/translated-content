---
title: "Notification: data プロパティ"
short-title: data
slug: Web/API/Notification/data
l10n:
  sourceCommit: e4c0939929e1b3e1fa3fd3da82b827fca3ed4c79
---

{{APIRef("Web Notifications")}}{{securecontext_header}} {{AvailableInWorkers}}

**`data`** は {{domxref("Notification")}} インターフェイスの読み取り専用プロパティで、{{domxref("Notification.Notification","Notification()")}} コンストラクターの `data` オプションで指定された通知の構造化されたデータのクローンを返します。

通知のデータは、通知と関連付けたい任意のデータを使用することができます。

## 値

構造化クローン。

## 例

次のスニペットは通知を発行します。単純な `options` オブジェクトを生成し、それから `Notification()` コンストラクターを使用して通知を発行します。

```js
const options = {
  body: "コードの提出に対して、新しいレビューコメントが 3 件追加されました。",
  data: {
    url: "https://example.com/review/12345",
    status: "open",
  },
};

const n = new Notification("レビューに関する新しいアクティビティ", options);

console.log(n.data); // データオブジェクトをログ出力
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [通知 API の使用](/ja/docs/Web/API/Notifications_API/Using_the_Notifications_API)

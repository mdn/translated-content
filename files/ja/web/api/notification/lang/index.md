---
title: "Notification: lang プロパティ"
short-title: lang
slug: Web/API/Notification/lang
l10n:
  sourceCommit: e7bc0ed5466f5834641d75d416fa81886cf6b37e
---

{{APIRef("Web Notifications")}}{{securecontext_header}} {{AvailableInWorkers}}

**`lang`** は {{domxref("Notification")}} インターフェイスの読み取り専用プロパティで、{{domxref("Notification.Notification","Notification()")}} コンストラクターの `lang` オプションで指定された通知の言語を示します。

言語は、{{glossary("BCP 47 language tag", "BCP 47 言語タグ")}}を表す文字列で指定します。

## 値

文字列で、言語タグを指定します。

## 例

次のスニペットは通知を発行するためのものです。単純な `options` オブジェクトが生成され、通知が `Notification()` コンストラクターを使用して発行されます。

```js
const options = {
  body: "コードの提出に対して、新しいレビューコメントが 3 件追加されました。",
  lang: "en-US",
};

const n = new Notification("レビューに関する新しいアクティビティ", options);

console.log(n.lang); // "en-US"
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [通知 API の使用](/ja/docs/Web/API/Notifications_API/Using_the_Notifications_API)

---
title: "NavigationHistoryEntry: dispose イベント"
short-title: dispose
slug: Web/API/NavigationHistoryEntry/dispose_event
l10n:
  sourceCommit: 60898650ee472d10cc15cb91c982fede0d0c5e34
---

{{APIRef("Navigation API")}}

**`dispose`** は {{domxref("NavigationHistoryEntry")}} インターフェイスのイベントで、項目が履歴項目リストに含まれなくなったときに発生します。

項目の破棄は、次の場合に発生します。

- 前方の履歴項目が消去された場合。詳しくは[項目の破棄に関する通知](https://github.com/wicg/navigation-api#notifications-on-entry-disposal)<sup>(英語)</sup>の例を参照してください。
- ユーザーが設定または提供されている UI コントロールを使用してブラウザーの履歴を消去した場合。
- 履歴の上限を超えた場合。これはどこにも指定されていませんが、ブラウザーには通常 50 ページの履歴上限があります。

## 構文

イベント名を {{domxref("EventTarget/addEventListener", "addEventListener()")}} で使用します。

```js-nolint
addEventListener("dispose", (event) => { })
```

または、インターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#onevent_プロパティの使用)に代入します。

```js-nolint
ondispose = (event) => { }
```

## イベント型

一般的な {{domxref("Event")}} です。

## 例

```js
navigation.addEventListener("currententrychange", () => {
  navigation.currentEntry.addEventListener("dispose", disposeHandler);
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Modern client-side routing: the Navigation API](https://developer.chrome.com/docs/web-platform/navigation-api/)<sup>(英語)</sup>
- [Navigation API explainer](https://github.com/WICG/navigation-api/blob/main/README.md)<sup>(英語)</sup>

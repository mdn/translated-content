---
title: "NavigationCurrentEntryChangeEvent: NavigationCurrentEntryChangeEvent() コンストラクター"
short-title: NavigationCurrentEntryChangeEvent()
slug: Web/API/NavigationCurrentEntryChangeEvent/NavigationCurrentEntryChangeEvent
l10n:
  sourceCommit: 7e14795a6ef2bf5e760c315ce64800dd1cd98c29
---

{{APIRef("Navigation API")}}

**`NavigationCurrentEntryChangeEvent()`** コンストラクターは、新しい {{domxref("NavigationCurrentEntryChangeEvent")}} オブジェクトを作成します。

## 構文

```js-nolint
new NavigationCurrentEntryChangeEvent(type, init)
```

### 引数

- `type`
  - : イベントの種類を表す文字列です。
- `init`
  - : {{domxref("Event/Event", "Event()")}} で定義されたプロパティに加えて、以下のプロパティを持つオブジェクトです。
    - `from`
      - : 移動先を表す {{domxref("NavigationHistoryEntry")}} オブジェクトです。
    - `navigationType` {{optional_inline}}
      - : 変更を発生させたナビゲーションの種類です。指定可能な値は `push`、`reload`、`replace`、`traverse` です。デフォルトは `null` です。

### 返値

新しい {{domxref("NavigationCurrentEntryChangeEvent")}} オブジェクトです。

## 例

開発者がこのコンストラクターを手動で使用することはありません。{{domxref("Navigation.currententrychange_event", "currententrychange")}} イベントが発生した結果としてハンドラーが呼び出されたとき、新しい `NavigationCurrentEntryChangeEvent` オブジェクトが構築されます。

```js
navigation.addEventListener("currententrychange", (event) => {
  console.log(event.navigationType);
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Modern client-side routing: the Navigation API](https://developer.chrome.com/docs/web-platform/navigation-api/)<sup>(英語)</sup>
- [Navigation API explainer](https://github.com/WICG/navigation-api/blob/main/README.md)<sup>(英語)</sup>

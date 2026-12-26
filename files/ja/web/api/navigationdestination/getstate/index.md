---
title: "NavigationDestination: getState() メソッド"
short-title: getState()
slug: Web/API/NavigationDestination/getState
l10n:
  sourceCommit: 7e14795a6ef2bf5e760c315ce64800dd1cd98c29
---

{{APIRef("Navigation API")}}

**`getState()`** は {{domxref("NavigationDestination")}} インターフェイスのメソッドで、移動先の {{domxref("NavigationHistoryEntry")}} またはナビゲーション操作（例: {{domxref("Navigation.navigate()", "navigate()")}}）に関連付けられた開発者指定の状態の複製を、必要に応じて返します。

## 構文

```js-nolint
getState()
```

### 引数

なし。

### 返値

状態を表す値です。任意の型を指定できます。

状態が定義されていない場合は `undefined` を返します。

### 例外

なし。

## 例

```js
navigation.addEventListener("navigate", (event) => {
  console.log(event.destination.getState());
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Modern client-side routing: the Navigation API](https://developer.chrome.com/docs/web-platform/navigation-api/)<sup>(英語)</sup>
- [Navigation API explainer](https://github.com/WICG/navigation-api/blob/main/README.md)<sup>(英語)</sup>
- 状態を更新できるメソッド — {{domxref("Navigation.navigate()")}}、{{domxref("Navigation.reload()")}}、{{domxref("Navigation.updateCurrentEntry()")}}

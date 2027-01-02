---
title: "Navigation: entries() メソッド"
short-title: entries()
slug: Web/API/Navigation/entries
l10n:
  sourceCommit: 7e14795a6ef2bf5e760c315ce64800dd1cd98c29
---

{{APIRef("Navigation API")}}

**`entries()`** は {{domxref("Navigation")}} インターフェイスのメソッドで、既存のすべての履歴項目を表す {{domxref("NavigationHistoryEntry")}} オブジェクトの配列を返します。

## 構文

```js-nolint
entries()
```

### 引数

なし。

### 返値

{{domxref("NavigationHistoryEntry")}} オブジェクトの配列です。

### 例外

なし。

## 例

### 履歴内の項目数を返す

```js
let numOfEntries = navigation.entries().length - 1;
```

### 高機能な戻るボタン

ページが提供する「戻る」ボタンは、過去の履歴項目を確認することで、再読み込み後でも戻ることができます。

```js
backButtonEl.addEventListener("click", () => {
  if (
    navigation.entries()[navigation.currentEntry.index - 1]?.url ===
    "/product-listing"
  ) {
    navigation.back();
  } else {
    // ユーザーが URL を直接入力するなど、
    // 別の方法でここへ到達した場合
    navigation.navigate("/product-listing", { history: "replace" });
  }
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Modern client-side routing: the Navigation API](https://developer.chrome.com/docs/web-platform/navigation-api/)<sup>(英語)</sup>
- [Navigation API explainer](https://github.com/WICG/navigation-api/blob/main/README.md)<sup>(英語)</sup>

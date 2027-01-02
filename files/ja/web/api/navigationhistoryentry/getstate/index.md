---
title: "NavigationHistoryEntry: getState() メソッド"
short-title: getState()
slug: Web/API/NavigationHistoryEntry/getState
l10n:
  sourceCommit: 7e14795a6ef2bf5e760c315ce64800dd1cd98c29
---

{{APIRef("Navigation API")}}

**`getState()`** は {{domxref("NavigationHistoryEntry")}} インターフェイスのメソッドで、この履歴項目に関連付けられた開発者指定の状態の複製を返します。

## 構文

```js-nolint
getState()
```

### 引数

なし。

### 返値

状態を表す値です。[構造化複製可能](/ja/docs/Web/API/Web_Workers_API/Structured_clone_algorithm)な任意のデータ型を指定できます。

状態が定義されていない場合、または現在の文書が完全にアクティブでない場合は `undefined` を返します。

### 例外

なし。

## 例

```js
async function handleReload() {
  // reload() を介して既存の状態を更新
  await navigation.reload({
    state: { ...navigation.currentEntry.getState(), newState: 3 },
  });

  // 現在の状態をコンソールに表示
  const current = navigation.currentEntry;
  console.log(current.getState());
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Modern client-side routing: the Navigation API](https://developer.chrome.com/docs/web-platform/navigation-api/)<sup>(英語)</sup>
- [Navigation API explainer](https://github.com/WICG/navigation-api/blob/main/README.md)<sup>(英語)</sup>
- 状態を更新できるメソッド — {{domxref("Navigation.navigate()")}}、{{domxref("Navigation.reload()")}}、{{domxref("Navigation.updateCurrentEntry()")}}

---
title: "NavigationActivation: navigationType プロパティ"
short-title: navigationType
slug: Web/API/NavigationActivation/navigationType
l10n:
  sourceCommit: 7e14795a6ef2bf5e760c315ce64800dd1cd98c29
---

{{APIRef("Navigation API")}}

**`navigationType`** は {{domxref("NavigationActivation")}} インターフェイスの読み取り専用プロパティで、ナビゲーションの種類を示す文字列を含みます。

## 値

{{domxref("NavigationActivation")}} が関連するナビゲーションの種類を表す文字列です。指定可能な値は次のとおりです。

- `push`: 新しい場所へ移動し、新しい項目を履歴リストに追加します。
- `reload`: {{domxref("NavigationActivation.entry")}} を再読み込みしました。
- `replace`: {{domxref("NavigationActivation.entry")}} が新しい履歴項目に置換されました。この新しい項目は同じ {{domxref("NavigationHistoryEntry.key", "key")}} を再利用しますが、異なる {{domxref("NavigationHistoryEntry.id", "id")}} が割り当てられます。
- `traverse`: ブラウザーが既存の履歴項目から別の既存の履歴項目へ移動しました。

## 例

```js
window.addEventListener("pageswap", (event) => {
  // 例えば、ページが非表示になった、またはナビゲーションが文書間の場合
  if (!event.viewTransition) return;

  // 戻る/進むナビゲーションではビュー遷移をスキップ
  if (event.activation.navigationType === "traverse") {
    event.viewTransition.skipTransition();
  }
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [ナビゲーション API](/ja/docs/Web/API/Navigation_API)
- [ビュー遷移 API](/ja/docs/Web/API/View_Transition_API)

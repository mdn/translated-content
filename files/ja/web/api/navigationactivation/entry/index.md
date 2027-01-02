---
title: "NavigationActivation: entry プロパティ"
short-title: entry
slug: Web/API/NavigationActivation/entry
l10n:
  sourceCommit: 7e14795a6ef2bf5e760c315ce64800dd1cd98c29
---

{{APIRef("Navigation API")}}

**`entry`** は {{domxref("NavigationActivation")}} インターフェイスの読み取り専用プロパティで、ナビゲーションにおける移動先 ("to") 文書の履歴項目を表す {{domxref("NavigationHistoryEntry")}} オブジェクトを含みます。移動先の文書がアクティブ化された時点の {{domxref("Navigation.currentEntry")}} プロパティと等価です。

`from` または `entry` の {{domxref("NavigationHistoryEntry")}} オブジェクトが履歴に保持されないため、`traverseTo()` メソッドの有効な移動先にならない場合があります。例えば、文書が `location.replace()` を使用してアクティブ化された場合や、初期項目が `history.replaceState()` によって置換された場合です。ただし、それらの項目の `url` プロパティと `getState()` メソッドにはアクセスできます。

## 値

{{domxref("NavigationHistoryEntry")}} オブジェクトです。

## 例

メインの {{domxref("NavigationActivation")}} ページを参照してください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [ナビゲーション API](/ja/docs/Web/API/Navigation_API)
- [ビュー遷移 API](/ja/docs/Web/API/View_Transition_API)

---
title: "NavigationActivation: from プロパティ"
short-title: from
slug: Web/API/NavigationActivation/from
l10n:
  sourceCommit: 7e14795a6ef2bf5e760c315ce64800dd1cd98c29
---

{{APIRef("Navigation API")}}

**`from`** は {{domxref("NavigationActivation")}} インターフェイスの読み取り専用プロパティで、ナビゲーションにおける移動元 ("from") 文書の履歴項目を表す {{domxref("NavigationHistoryEntry")}} オブジェクトを含みます。

## 値

{{domxref("NavigationHistoryEntry")}} オブジェクト、または移動元の文書が次の場合は `null` です。

- 移動先の文書と同一オリジンでない。
- 最初の `about:blank` 文書である。

## 例

メインの {{domxref("NavigationActivation")}} ページを参照してください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [ナビゲーション API](/ja/docs/Web/API/Navigation_API)
- [ビュー遷移 API](/ja/docs/Web/API/View_Transition_API)

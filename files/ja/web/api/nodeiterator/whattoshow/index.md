---
title: "NodeIterator: whatToShow プロパティ"
short-title: whatToShow
slug: Web/API/NodeIterator/whatToShow
l10n:
  sourceCommit: 30ae43a0c98ab92f750fd571d7a3a8ee8b15b4c0
---

{{APIRef("DOM")}}

**`NodeIterator.whatToShow`** 読み取り専用プロパティは、{{domxref("NodeIterator")}} が返すノードの型を示すビットマスクを表す `unsigned integer` を表します。

## 値

負でない整数です。指定可能な値の一覧については、[`document.createNodeIterator()`](/ja/docs/Web/API/Document/createNodeIterator#whattoshow) を参照してください。

## 例

```js
const nodeIterator = document.createNodeIterator(
  document.body,
  NodeFilter.SHOW_ELEMENT | NodeFilter.SHOW_COMMENT | NodeFilter.SHOW_TEXT,
  { acceptNode: (node) => NodeFilter.FILTER_ACCEPT },
);
if (
  nodeIterator.whatToShow & NodeFilter.SHOW_ALL ||
  nodeIterator.whatToShow & NodeFilter.SHOW_COMMENT
) {
  // nodeIterator はコメントを表示します
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- このプロパティが属するインターフェイス: {{domxref("NodeIterator")}}

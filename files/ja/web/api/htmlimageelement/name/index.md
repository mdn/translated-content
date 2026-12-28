---
title: "HTMLImageElement: name プロパティ"
short-title: name
slug: Web/API/HTMLImageElement/name
l10n:
  sourceCommit: ca6052779ddca9f6d99665f12c39aa2d85d85733
---

{{APIRef("HTML DOM")}}

**`name`** は {{domxref("HTMLImageElement")}} インターフェイスの非推奨プロパティは、要素の名前を指定します。これは `<img>` 要素の [`name`](/ja/docs/Web/HTML/Reference/Elements/img#name) コンテンツ属性を反映します。全ての要素で利用可能な {{domxref("Element.id", "id")}} プロパティに置き換えられ、互換性の理由でのみ残されています。

## 値

画像を参照するための名前を指定する文字列。

## 例

### name 属性の設定

```js
const img = new Image();
img.src = "example.png";
img.alt = "An example picture";
img.name = "example-img";
```

代わりに `id` プロパティを設定してください。

```js
img.id = "example-img";
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

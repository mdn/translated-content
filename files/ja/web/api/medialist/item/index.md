---
title: "MediaList: item() メソッド"
short-title: item()
slug: Web/API/MediaList/item
l10n:
  sourceCommit: cfb7587e3e3122630ad6cbd94d834ecadbe0a746
---

{{APIRef("CSSOM")}}

`item()` は {{domxref("MediaList")}} インターフェイスのメソッドで、指定された `index` にあるメディアクエリーを返し、指定された `index` が存在しない場合は `null` を返します。

## 構文

```js-nolint
item(index)
[index]
```

> [!NOTE]
> 角括弧 (`[]`) の構文は、`item()` の構文の代わりに使用できます。

### 引数

- `index`
  - : 整数です。

### 返値

角括弧 (`[]`) の構文を使用した際に指定されたインデックスに項目がない場合、`undefined` を返します。

## 例

以下のコードは、現在の文書に適用される最初のスタイルシートに関連付けられている `MediaList` に格納されたメディアクエリーをコンソールに出力します。

```js
const stylesheet = document.styleSheets[0];
console.log(stylesheet.media.length);
console.log(stylesheet.media.item(0)); // "print" などの文字列を返す
console.log(stylesheet.media.item(5)); // 5 番目の項目がない場合は null を返す
console.log(stylesheet.media[1]); // "print" などの文字列を返す
console.log(stylesheet.media[5]); // 5 番目の項目がない場合は undefined を返す
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

---
title: "MediaList: length プロパティ"
short-title: length
slug: Web/API/MediaList/length
l10n:
  sourceCommit: 48df6f9341153cd1f3021f5042f337ba0346f910
---

{{APIRef("CSSOM")}}

**`length`** は {{DOMxRef("MediaList")}} インターフェイスの読み取り専用プロパティで、リスト内のメディアクエリーの数を返します。

## 値

正の整数です。

## 例

以下のコードは、現在の文書に適用される最初のスタイルシートに関連付けられている `MediaList` 内に格納されているメディアクエリーの数をコンソールに出力します。

```js
const stylesheets = document.styleSheets;
const stylesheet = stylesheets[0];
console.log(stylesheet.media.length);
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

---
title: "MediaList: mediaText プロパティ"
short-title: mediaText
slug: Web/API/MediaList/mediaText
l10n:
  sourceCommit: 63cbf204323f117a2a80c7aa6273e50253ab9d07
---

{{APIRef("CSSOM")}}

**`mediaText`** は {{domxref("MediaList")}} インターフェイスの{{Glossary("stringifier", "文字列化")}}プロパティで、この `MediaList` をテキストとして表す文字列を返します。
新しい `MediaList` を設定することもできます。

## 値

スタイルシートのメディアクエリーを表す文字列です。
それぞれは、`screen and (width >= 480px), print` のようにカンマで区切られます。

文書に新しいメディアクエリーを設定したい場合は、`screen, print` のように、カンマで区切って文字列を指定する必要があります。
`MediaList` は生きたリストであることに注意してください。
`mediaText` によってリストを更新すると、文書の動作がすぐに更新されます。

`null` を設定すると、`null` 値は空文字列 (`""`) に変換されるため、`ml.mediaText = null` は `ml.mediaText = ""` と等価になります。

## 例

以下のコードは、現在の文書に適用される最初のスタイルシートの `MediaList` のテキスト表現をコンソールに出力します。

```js
const stylesheets = document.styleSheets;
let stylesheet = stylesheets[0];
console.log(stylesheet.media.mediaText);
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

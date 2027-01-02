---
title: "CSSMediaRule: media プロパティ"
short-title: media
slug: Web/API/CSSMediaRule/media
l10n:
  sourceCommit: c053b4b3bb0f34736e9f4402d4254830670af723
---

{{ APIRef("CSSOM") }}

**`media`** は {{domxref("CSSMediaRule")}} インターフェイスの読み取り専用プロパティで、{{cssxref("@media")}} ルールのメディアクエリーリストを表す {{domxref("MediaList")}} オブジェクトを含みます。

## 値

{{domxref("MediaList")}} オブジェクトです。

`media` プロパティ自体は読み取り専用です。`MediaList` オブジェクトを置き換えることはできませんが、`media` プロパティへ直接代入できます。これは {{domxref("MediaList/mediaText", "mediaText")}} プロパティへ代入することと同等です。また、{{domxref("MediaList/appendMedium", "appendMedium()")}} メソッドや {{domxref("MediaList/deleteMedium", "deleteMedium()")}} メソッドを使用して `MediaList` オブジェクトを変更できます。

## 例

この CSS には、単一のスタイルルールを持つメディアクエリーが含まれています。これは `document.styleSheets[0].cssRules` が返す最初の {{domxref("CSSRule")}} になります。
したがって、 `myRules[0].media` を呼び出すと、メディアクエリーを表す {{domxref("MediaList")}} オブジェクトを返します。

```css
@media (width >= 500px) {
  body {
    color: blue;
  }
}
```

```js
let myRules = document.styleSheets[0].cssRules;
console.log(myRules[0].media); // a MediaList
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

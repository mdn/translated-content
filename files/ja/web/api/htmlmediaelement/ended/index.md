---
title: "HTMLMediaElement: ended プロパティ"
short-title: ended
slug: Web/API/HTMLMediaElement/ended
l10n:
  sourceCommit: ae380dd2b211ab497e064d4074ff81e71cb91a00
---

{{APIRef("HTML DOM")}}

**`ended`** は {{domxref("HTMLMediaElement")}} インターフェイスの読み取り専用プロパティで、メディア要素が再生を終了したかどうかを示します。

## 値

論理値で、要素に含まれているメディアの再生が終了した場合に `true` となります。

メディアのソースが {{domxref("MediaStream")}} の場合、ストリームの {{domxref("MediaStream.active", "active")}} プロパティの値が `false` であれば、この値は `true` です。

## 例

```js
const obj = document.createElement("video");
console.log(obj.ended); // false
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("HTMLMediaElement")}}: `HTMLMediaElement.ended` プロパティを定義しているインターフェイス
- {{domxref("MediaStream")}}
- {{domxref("MediaStream.active")}}

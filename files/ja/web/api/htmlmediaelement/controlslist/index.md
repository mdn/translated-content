---
title: "HTMLMediaElement: controlsList プロパティ"
short-title: controlsList
slug: Web/API/HTMLMediaElement/controlsList
l10n:
  sourceCommit: ae380dd2b211ab497e064d4074ff81e71cb91a00
---

{{APIRef("HTML DOM")}}

**`controlsList`** は {{domxref("HTMLMediaElement")}} インターフェイスの読み取り専用プロパティで、ユーザーエージェントが自分自身で一連のコントロールを表示するときに、メディア要素上に表示するコントロールを選択することを支援する DOMTokenList を返します。この DOMTokenList は、3 つの使用可能な値 `nodownload`、`nofullscreen`、`noremoteplayback` のうちの 1 つ以上を取ります。

## 値

{{domxref("DOMTokenList")}} です。

`controlsList` の値は、文字列を {{domxref("DOMTokenList/value", "value")}} プロパティの値として指定することで設定できます。

## 例

### controlsList プロパティの取得

`controlsList` プロパティは、現在設定されている値を含む {{domxref("DOMTokenList")}} オブジェクトを返します。

```js
const video = document.createElement("video");
console.log(video.controlsList.value); // ""

video.controlsList.add("noremoteplayback");
console.log(video.controlsList.value); // "noremoteplayback"
```

### controlsList プロパティの設定

新しい値を含む文字列を直接代入することで、`controlsList` を変更することもできます。

```js
const audio = document.createElement("audio");
audio.controlsList = "nodownload";
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Chrome HTMLMediaElement controlsList Sample](https://googlechrome.github.io/samples/media/controlslist.html)

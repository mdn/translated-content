---
title: "MediaQueryList: media プロパティ"
short-title: media
slug: Web/API/MediaQueryList/media
l10n:
  sourceCommit: b9569fcd65bb09ea7e032ef0938185eccdc2d9c4
---

{{APIRef("CSSOM view API")}}

**`media`** は {{DOMxRef("MediaQueryList")}} インターフェイスの読み取り専用プロパティであり、シリアライズされたメディアクエリーを表す文字列を返します。

### 値

文字列で、シリアライズされたメディアクエリーを表します。

## 例

この例では、`(width <= 600px)` のメディアクエリーを実行し、`MediaQueryList` の `media` プロパティの結果の値を {{HTMLElement("span")}} の中に表示します。

### HTML

```html
<span class="mq-value"></span>
```

`<span>` は出力を受け取るためのものです。

```css hidden
.mq-value {
  font:
    18px "Arial",
    sans-serif;
  font-weight: bold;
  color: #8888ff;
  padding: 0.4em;
  border: 1px solid #ddddee;
}
```

### JavaScript

```js
let mql = window.matchMedia("(width <= 600px)");

document.querySelector(".mq-value").innerText = mql.media;
```

この JavaScript コードは一致させるメディアクエリーを {{DOMxRef("Window.matchMedia", "matchMedia()")}} に渡してコンパイルし、それから `<span>` の {{DOMxRef("HTMLElement.innerText", "innerText")}} に結果の `media` プロパティの値を設定します。

### 結果

{{EmbedLiveSample("Examples", "100%", "60")}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [メディアクエリー](/ja/docs/Web/CSS/Guides/Media_queries/Using)
- [プログラムによるメディアクエリーの評価](/ja/docs/Web/CSS/Guides/Media_queries/Testing)
- {{DOMxRef("window.matchMedia()")}}
- {{DOMxRef("MediaQueryList")}}
- {{DOMxRef("MediaQueryListEvent")}}

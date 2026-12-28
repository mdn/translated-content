---
title: "HTMLImageElement: useMap プロパティ"
short-title: useMap
slug: Web/API/HTMLImageElement/useMap
l10n:
  sourceCommit: 7b9f3c730d1909846f80c70d84ac265d93d82af2
---

{{APIRef("HTML DOM")}}

**`useMap`** は {{domxref("HTMLImageElement")}} インターフェイスのプロパティで、この画像に適用するクライアントサイドイメージマップの名前を提供します。`<img>` 要素の [`usemap`](/ja/docs/Web/HTML/Reference/Elements/img#usemap) コンテンツ属性を反映します。

## 値

ハッシュ記号 `#` と、イメージマップを定義する {{HTMLElement("map")}} 要素の [`name`](/ja/docs/Web/HTML/Reference/Elements/map#name) が続く文字列です。

## 例

### useMap の使用

次のような `<map>` を考えてみましょう。

```html
<map name="mainmenu-map">
  <area
    shape="circle"
    coords="25, 25, 75"
    href="/index.html"
    alt="Return to home page" />
  <area shape="rect" coords="25, 25, 100, 150" href="/index.html" alt="Shop" />
</map>
```

`mainmenu-map` という名前のイメージマップがあるとすると、次のようにイメージマップを参照する画像を動的に構築することができます。

```js
const image = new Image();
image.src = "menu-box.png";
image.alt = "";
image.useMap = "#mainmenu-map";
```

他の例（インタラクティブなものもあります）については、{{HTMLElement("map")}} 要素と {{HTMLElement("area")}} 要素に関する記事、および[イメージマップの使用法](/ja/docs/Web/HTML/How_to/Add_a_hit_map_on_top_of_an_image)を参照してください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [画像の上にヒットマップを追加する](/ja/docs/Web/HTML/How_to/Add_a_hit_map_on_top_of_an_image)
- {{HTMLElement("map")}}
- {{HTMLElement("area")}}

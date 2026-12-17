---
title: <mpath>
slug: Web/SVG/Reference/Element/mpath
l10n:
  sourceCommit: 22e5d6f90b94be456957fd055503e6014d173cc5
---

**`<mpath>`** は [SVG](/ja/docs/Web/SVG) における {{SVGElement("animateMotion")}} 要素のサブ要素で、モーションパスの定義として外部の {{SVGElement("path")}} 要素を参照する機能を提供します。

## 使用コンテキスト

{{svginfo}}

## 属性

### グローバル属性

- [コア属性](/ja/docs/Web/SVG/Reference/Attribute#core_attributes)
- [イベント属性](/ja/docs/Web/SVG/Reference/Attribute#event_attributes)

### 特有の属性

- {{SVGAttr("href")}}
- {{SVGAttr("xlink:href")}} {{deprecated_inline}}

## DOM インターフェイス

この要素は {{domxref("SVGMPathElement")}} インターフェイスを実装しています。

## 例

### SVG

```html
<svg
  width="100%"
  height="100%"
  viewBox="0 0 500 300"
  xmlns="http://www.w3.org/2000/svg"
  xmlns:xlink="http://www.w3.org/1999/xlink">
  <rect
    x="1"
    y="1"
    width="498"
    height="298"
    fill="none"
    stroke="blue"
    stroke-width="2" />

  <!-- モーションパスの輪郭を青色で描き、
       始点、中点、終点に小さな円を3つ配置 -->
  <path
    id="path1"
    d="M100,250 C 100,50 400,50 400,250"
    fill="none"
    stroke="blue"
    stroke-width="7.06" />
  <circle cx="100" cy="250" r="17.64" fill="blue" />
  <circle cx="250" cy="100" r="17.64" fill="blue" />
  <circle cx="400" cy="250" r="17.64" fill="blue" />

  <!-- モーションパスに沿って移動する三角形です。
       原点のすぐ上で底辺が水平方向の中央に配置され、
       上向きの向きに定義されています。 -->
  <path
    d="M-25,-12.5 L25,-12.5 L 0,-87.5 z"
    fill="yellow"
    stroke="red"
    stroke-width="7.06">
    <!-- モーションパスのアニメーションを定義 -->
    <animateMotion dur="6s" repeatCount="indefinite" rotate="auto">
      <mpath href="#path1" />
    </animateMotion>
  </path>
</svg>
```

### 結果

{{EmbedLiveSample("Example", 250, 400)}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{SVGElement("animateMotion")}}

---
title: <defs>
slug: Web/SVG/Reference/Element/defs
l10n:
  sourceCommit: 22e5d6f90b94be456957fd055503e6014d173cc5
---

**`<defs>`** は [SVG](/ja/docs/Web/SVG) の要素で、後で使用するグラフィックオブジェクトを格納します。`<defs>` 要素内に作成されたオブジェクトは直接レンダリングされません。表示するには（例えば {{SVGElement("use")}} 要素で）参照する必要があります。

グラフィックオブジェクトはどこからでも参照できますが、これらのオブジェクトを `<defs>` 要素の内部で定義すると、SVG コンテンツが理解しやすくなり、文書全体のアクセシビリティにも有益です。

## 使用コンテキスト

{{svginfo}}

## 属性

### グローバル属性

- [コア属性](/ja/docs/Web/SVG/Reference/Attribute#コア属性)
- [イベント属性](/ja/docs/Web/SVG/Reference/Attribute#イベント属性)

### 特有の属性

- [プレゼンテーション属性](/ja/docs/Web/SVG/Reference/Attribute#プレゼンテーション属性)

## DOM インターフェイス

この要素は {{domxref("SVGDefsElement")}} インターフェイスを実装しています。

## 例

```css hidden
html,
body,
svg {
  height: 100%;
}
```

```html
<svg viewBox="0 0 10 10" xmlns="http://www.w3.org/2000/svg">
  <!-- 使用するグラフィックオブジェクト -->
  <defs>
    <circle id="myCircle" cx="0" cy="0" r="5" />

    <linearGradient id="myGradient" gradientTransform="rotate(90)">
      <stop offset="20%" stop-color="gold" />
      <stop offset="90%" stop-color="red" />
    </linearGradient>
  </defs>

  <!-- グラフィックオブジェクトを使用 -->
  <use x="5" y="5" href="#myCircle" fill="url('#myGradient')" />
</svg>
```

{{EmbedLiveSample('Example', 150, '100%')}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

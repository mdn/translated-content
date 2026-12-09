---
title: patternUnits
slug: Web/SVG/Reference/Attribute/patternUnits
l10n:
  sourceCommit: 04a0e78cf3119afe2a99e6449f6b74976654d69d
---

**`patternUnits`** 属性は、{{ SVGElement("pattern") }} 要素の幾何プロパティに使用する座標系を示します。

この属性は、次の SVG 要素で使用できます。

- {{SVGElement('pattern')}}

## 要素

この属性は、以下の節で説明する SVG 要素で使用できます。

### `<pattern>`

{{SVGElement('pattern')}} において、`patternUnits` は要素の幾何プロパティ（{{ SVGAttr("x") }}、{{ SVGAttr("y") }}、{{ SVGAttr("width") }}、{{ SVGAttr("height") }}）に使用する座標系を定義します。

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">値</th>
      <td><code>userSpaceOnUse</code> | <code>objectBoundingBox</code></td>
    </tr>
    <tr>
      <th scope="row">デフォルト値</th>
      <td><code>objectBoundingBox</code></td>
    </tr>
    <tr>
      <th scope="row">アニメーション</th>
      <td>可</td>
    </tr>
  </tbody>
</table>

- `userSpaceOnUse`
  - : この値は、幾何プロパティのすべての座標が、パターンが適用されたときに定義されたユーザー座標系を参照することを示します。
- `objectBoundingBox`
  - : この値は、幾何プロパティのすべての座標が、パターンが適用される要素の境界ボックスの分数またはパーセント値を表すことを示します。境界ボックスは、{{ SVGElement("pattern") }} の内容が `"0 0 1 1"` の {{ SVGAttr("viewBox") }} に関連付けられている場合と同じものと考えられます。

## 例

```css hidden
html,
body,
svg {
  height: 100%;
}
```

```html
<svg viewBox="0 0 200 100" xmlns="http://www.w3.org/2000/svg">
  <!-- すべての幾何プロパティは、現在のユーザー空間からの相対値です -->
  <pattern
    id="p1"
    x="12.5"
    y="12.5"
    width="25"
    height="25"
    patternUnits="userSpaceOnUse">
    <circle cx="10" cy="10" r="10" />
  </pattern>

  <!-- すべての幾何プロパティは、対象の境界ボックスからの相対値です -->
  <pattern
    id="p2"
    x=".125"
    y=".125"
    width=".25"
    height=".25"
    patternUnits="objectBoundingBox">
    <circle cx="10" cy="10" r="10" />
  </pattern>

  <!-- ユーザー空間のタイルを持つ左側の正方形 -->
  <rect x="10" y="10" width="80" height="80" fill="url(#p1)" />

  <!-- 境界ボックスのタイルを持つ右側の正方形 -->
  <rect x="110" y="10" width="80" height="80" fill="url(#p2)" />
</svg>
```

{{EmbedLiveSample("Examples", '100%', 200)}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

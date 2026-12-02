---
title: patternContentUnits
slug: Web/SVG/Reference/Attribute/patternContentUnits
l10n:
  sourceCommit: 04a0e78cf3119afe2a99e6449f6b74976654d69d
---

**`patternContentUnits`** 属性は、{{ SVGElement("pattern") }} 要素の内容に使用する座標系を指定します。

> [!NOTE]
> {{ SVGElement("pattern") }} 要素に {{ SVGAttr("viewBox") }} 属性が指定された場合、この属性は効果がありません。

この属性は、次の SVG 要素で使用できます。

- {{SVGElement('pattern')}}

## 要素

この属性は、以下の節で説明する SVG 要素で使用できます。

### `<pattern>`

{{SVGElement('pattern')}} において、`patternContentUnits` は要素の内容に使用する座標系を定義します。

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">値</th>
      <td><code>userSpaceOnUse</code> | <code>objectBoundingBox</code></td>
    </tr>
    <tr>
      <th scope="row">デフォルト値</th>
      <td><code>userSpaceOnUse</code></td>
    </tr>
    <tr>
      <th scope="row">アニメーション</th>
      <td>可</td>
    </tr>
  </tbody>
</table>

- `userSpaceOnUse`
  - : この値は、{{SVGElement('pattern')}} 要素内のすべての座標が、パターンタイルの作成時に定義されたユーザー座標系を参照することを示します。
- `objectBoundingBox`
  - : この値は、{{SVGElement('pattern')}} 要素内のすべての座標が、パターンを適用する要素の境界ボックスを基準にしていることを示します。境界ボックスは、幅と高さが 100% のパターンタイルにおいて、{{ SVGElement("pattern") }} の内容が `"0 0 1 1"` の {{ SVGAttr("viewBox") }} に関連付けられている場合と同じものと考えられます。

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
  <!--
  内容座標と値の計算に現在の座標ユーザー空間を使用するパターンタイルです。
  タイルのサイズは、対象要素の境界ボックスを基準に計算されることに注意してください。
  -->
  <pattern
    id="p1"
    width="20%"
    height="20%"
    patternContentUnits="userSpaceOnUse">
    <circle cx="10" cy="10" r="10" />
  </pattern>

  <!--
  内容座標と値の計算に対象要素の境界ボックスを使用するパターンタイルです。
  タイルのサイズも対象要素の境界ボックスを基準に計算されることに注意してください。
  -->
  <pattern
    id="p2"
    width="20%"
    height="20%"
    patternContentUnits="objectBoundingBox">
    <circle cx=".1" cy=".1" r=".1" />
  </pattern>

  <!-- ユーザー空間のタイルを持つ左側の正方形 -->
  <rect x="10" y="10" width="80" height="80" fill="url(#p1)" />

  <!-- 境界ボックスのタイルを持つ右側の正方形 -->
  <rect x="110" y="10" width="80" height="80" fill="url(#p2)" />
</svg>
```

{{EmbedLiveSample('Examples', 150, '100%')}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

---
title: orient
slug: Web/SVG/Reference/Attribute/orient
l10n:
  sourceCommit: 3e543cdfe8dddfb4774a64bf3decdcbab42a4111
---

**`orient`** 属性は、マーカーを図形上の配置位置に配置したときに、マーカーをどのように回転させるかを示します。

この属性は次の SVG 要素で使用できます。

- {{SVGElement("marker")}}

## 例

```css hidden
html,
body,
svg {
  height: 100%;
}
```

```html
<svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker
      id="arrow"
      viewBox="0 0 10 10"
      refX="5"
      refY="5"
      markerWidth="6"
      markerHeight="6"
      orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" />
    </marker>

    <marker
      id="dataArrow"
      viewBox="0 0 10 10"
      refX="5"
      refY="5"
      markerWidth="6"
      markerHeight="6"
      orient="-65deg">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="red" />
    </marker>
  </defs>

  <polyline
    points="10,10 10,90 90,90"
    fill="none"
    stroke="black"
    marker-start="url(#arrow)"
    marker-end="url(#arrow)" />

  <polyline
    points="15,80 29,50 43,60 57,30 71,40 85,15"
    fill="none"
    stroke="grey"
    marker-start="url(#dataArrow)"
    marker-mid="url(#dataArrow)"
    marker-end="url(#dataArrow)" />
</svg>
```

{{EmbedLiveSample("例", "220", "220")}}

## 使用上の注意

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">値</th>
      <td>
        <code>auto</code> | <code>auto-start-reverse</code> |
        {{cssxref("angle")}} | {{cssxref("number")}}
      </td>
    </tr>
    <tr>
      <th scope="row">デフォルト値</th>
      <td><code>0</code></td>
    </tr>
    <tr>
      <th scope="row">アニメーション</th>
      <td>可（加算不可）</td>
    </tr>
  </tbody>
</table>

- `auto`
  - : この値は、マーカーを配置した位置でのパスに対して相対的な方向をマーカーの正の x 軸が指すようにマーカーを回転させることを示します。
- `auto-start-reverse`
  - : {{SVGAttr("marker-start")}} によって配置される場合、マーカーは `auto` を指定した場合に使用される向きから 180° 回転します。それ以外のマーカーでは、`auto-start-reverse` は `auto` と同じ意味です。

    > [!NOTE]
    > これにより、パスの始点と終点の両方で使用できる単一の矢印マーカー、つまり両端から外側を指すマーカーを定義できます。

- `<angle>`
  - : この値は、図形の正の x 軸とマーカーの正の x 軸の間で測定される角度を指定します。

    > [!NOTE]
    > 例えば、値に `45` を指定した場合、図形の座標系でマーカーの正の x 軸は右下を指します。

- `<number>`
  - : この値は角度を度で示します。マーカーは、図形の正の x 軸とマーカーの正の x 軸の間で測定される指定の角度になるように回転します。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

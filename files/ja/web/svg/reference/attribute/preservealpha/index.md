---
title: preserveAlpha
slug: Web/SVG/Reference/Attribute/preserveAlpha
l10n:
  sourceCommit: a9063bb88f28dc2a9b32e39f060ab6930663da52
---

**`preserveAlpha`** 属性は、{{SVGElement("feConvolveMatrix")}} 要素がアルファ透過率をどのように処理するかを示します。

この属性は次の SVG 要素で使用できます。

- {{SVGElement("feConvolveMatrix")}}

## 例

```css hidden
html,
body,
svg {
  height: 100%;
}
```

```html
<svg viewBox="0 0 420 200" xmlns="http://www.w3.org/2000/svg">
  <filter id="convolveMatrix1" x="0" y="0" width="100%" height="100%">
    <feConvolveMatrix kernelMatrix="1 -1 2 0 0 0 0 0 -2" preserveAlpha="true" />
  </filter>
  <filter id="convolveMatrix2" x="0" y="0" width="100%" height="100%">
    <feConvolveMatrix
      kernelMatrix="1 -1 2 0 0 0 0 0 -2"
      preserveAlpha="false" />
  </filter>

  <image
    href="mdn_logo_only_color.png"
    width="200"
    height="200"
    filter="url(#convolveMatrix1)" />
  <image
    x="220"
    href="mdn_logo_only_color.png"
    width="200"
    height="200"
    filter="url(#convolveMatrix2)" />
</svg>
```

{{EmbedLiveSample("例", "420", "200")}}

## 使用上の注意

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">デフォルト値</th>
      <td><code>false</code></td>
    </tr>
    <tr>
      <th scope="row">値</th>
      <td><code>true</code> | <code>false</code></td>
    </tr>
    <tr>
      <th scope="row">アニメーション</th>
      <td>可</td>
    </tr>
  </tbody>
</table>

- `true`
  - : この値は、畳み込みを色情報のチャンネルにのみ適用することを示します。この場合、フィルターはまず色情報の値からアルファ値による乗算を一時的に解除し、カーネルを適用した後、最後の段階としてアルファ値による乗算を再度適用します。
- `false`
  - : この値は、畳み込みをアルファチャンネルを含むすべてのチャンネルに適用することを示します。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

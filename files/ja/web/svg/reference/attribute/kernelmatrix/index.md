---
title: kernelMatrix
slug: Web/SVG/Reference/Attribute/kernelMatrix
l10n:
  sourceCommit: a9063bb88f28dc2a9b32e39f060ab6930663da52
---

**`kernelMatrix`** 属性は、{{SVGElement("feConvolveMatrix")}} 要素のカーネル行列を構成する数値のリストを定義します。

値は空白文字やカンマで区切ります。リスト内の項目数は、{{SVGAttr("order")}} 属性で定義される `<orderX>` × `<orderY>` に等しくなければなりません。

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
    <feConvolveMatrix kernelMatrix="1 1 0 0 0 0 0 0 -1" />
  </filter>
  <filter id="convolveMatrix2" x="0" y="0" width="100%" height="100%">
    <feConvolveMatrix kernelMatrix="-1 0 0 0 0 0 0 0 1" />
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
      <th scope="row">値</th>
      <td>
        <code
          ><a href="/ja/docs/Web/SVG/Guides/Content_type#list-of-ts"
            >&#x3C;数値のリスト></a
          ></code
        >
      </td>
    </tr>
    <tr>
      <th scope="row">デフォルト値</th>
      <td><em>なし</em></td>
    </tr>
    <tr>
      <th scope="row">アニメーション</th>
      <td>可</td>
    </tr>
  </tbody>
</table>

- `<数値のリスト>`
  - : 畳み込みのカーネル行列を構成する {{cssxref("number")}} のリストです。値は空白文字やカンマで区切ります。リスト内の項目数は、`<orderX>` × `<orderY>` に等しくなければなりません。

    `orderX` \* `orderY` の結果が値のリスト内の項目数と等しくない場合、フィルタープリミティブは通過フィルターとして動作します。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

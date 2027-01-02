---
title: title
slug: Web/SVG/Reference/Attribute/title
l10n:
  sourceCommit: 8ae90c06d95ae6d0ccae0feb06ccab676fafbd24
---

**`title`** 属性は、SVG 要素の説明用のタイトルを指定します。{{SVGElement("style")}} 要素で使用した場合、代替スタイルシートの公開や選択に使用する識別子として機能します。この属性は次の SVG 要素で使用できます。

- {{SVGElement("style")}}

## 例

```html
<svg viewBox="0 0 100 20" xmlns="http://www.w3.org/2000/svg">
  <style title="Default Style">
    circle {
      fill: gold;
    }
  </style>
  <circle cx="10" cy="10" r="5" />
</svg>
```

{{EmbedLiveSample("例", 150, "100%")}}

## 使用上の注意

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">値</th>
      <td>
        <code>string</code>
      </td>
    </tr>
    <tr>
      <th scope="row">デフォルト値</th>
      <td><code>なし</code></td>
    </tr>
    <tr>
      <th scope="row">アニメーション</th>
      <td>不可</td>
    </tr>
  </tbody>
</table>

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{SVGElement("style")}}

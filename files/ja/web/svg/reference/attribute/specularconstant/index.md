---
title: specularConstant
slug: Web/SVG/Reference/Attribute/specularConstant
l10n:
  sourceCommit: a9063bb88f28dc2a9b32e39f060ab6930663da52
---

**`specularConstant`** 属性は、鏡面照明の反射比率を制御します。[フォン照明モデル](https://ja.wikipedia.org/wiki/Phongの反射モデル)の k<sub>s</sub> 値を表します。値が大きいほど、反射が強くなります。

この属性は次の SVG 要素で使用できます。

- {{SVGElement("feSpecularLighting")}}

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
  <filter id="specularLighting1" x="0" y="0" width="100%" height="100%">
    <feSpecularLighting in="SourceGraphic" specularConstant="1.2">
      <fePointLight x="60" y="60" z="20" />
    </feSpecularLighting>
  </filter>
  <filter id="specularLighting2" x="0" y="0" width="100%" height="100%">
    <feSpecularLighting in="SourceGraphic" specularConstant="0.8">
      <fePointLight x="60" y="60" z="20" />
    </feSpecularLighting>
  </filter>

  <rect x="0" y="0" width="200" height="200" filter="url(#specularLighting1)" />
  <rect
    x="220"
    y="0"
    width="200"
    height="200"
    filter="url(#specularLighting2)" />
</svg>
```

{{EmbedLiveSample("例", "420", "200")}}

## 使用上の注意

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">値</th>
      <td>{{cssxref("number")}}</td>
    </tr>
    <tr>
      <th scope="row">デフォルト値</th>
      <td><code>1</code></td>
    </tr>
    <tr>
      <th scope="row">アニメーション</th>
      <td>可</td>
    </tr>
  </tbody>
</table>

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [ウィキペディアのフォンの反射モデルの説明](https://ja.wikipedia.org/wiki/Phongの反射モデル)

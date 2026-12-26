---
title: offset
slug: Web/SVG/Reference/Attribute/offset
l10n:
  sourceCommit: 8ae90c06d95ae6d0ccae0feb06ccab676fafbd24
---

**`offset`** 属性は、グラデーションの色経由点をグラデーションベクトルに沿って配置する位置、または成分転送関数で使用するオフセット値を定義します。

- {{SVGElement("stop")}} 要素では、線形グラデーションベクトルに沿ったグラデーションの色の位置、または小さい／内側の円形の縁と大きい／外側の円形の縁の間の距離に対する小数のベクトルを示します。
- 成分転送関数要素 ({{SVGElement("feFuncR")}}、{{SVGElement("feFuncG")}}、{{SVGElement("feFuncB")}}、{{SVGElement("feFuncA")}}) では、`gamma` 転送関数の結果に加える定数を定義します。一方、ほかの `type` 値では効果を持ちません。

## 例

### グラデーションの色経由点のオフセット

```css hidden
html,
body,
svg {
  height: 100%;
}
```

```html
<svg viewBox="0 0 20 10" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <linearGradient id="linear-gradient">
      <stop offset="6%" stop-color="black" />
      <stop offset="70%" stop-color="grey" />
    </linearGradient>
    <radialGradient id="radial-gradient">
      <stop offset="0%" stop-color="gold" />
      <stop offset="95%" stop-color="grey" />
    </radialGradient>
  </defs>
  <circle cx="5" cy="5" r="4" fill="url('#linear-gradient')" />
  <circle cx="15" cy="5" r="4" fill="url('#radial-gradient')" />
</svg>
```

{{EmbedLiveSample("gradient_stop_offset", 150, "100%")}}

### 成分転送のオフセット

```html
<svg viewBox="0 0 200 40" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <filter id="gamma-filter">
      <feComponentTransfer>
        <feFuncR type="gamma" amplitude="2" exponent="3" offset="0.2" />
        <feFuncG type="gamma" amplitude="2" exponent="3" offset="0.3" />
        <feFuncB type="gamma" amplitude="2" exponent="3" offset="0.5" />
      </feComponentTransfer>
    </filter>
  </defs>
  <text x="60" y="25" filter="url(#gamma-filter)">GammaFunc</text>
</svg>
```

{{EmbedLiveSample("component_transfer_offset", 150, "100%")}}

## 使用上の注意

### 色経由点

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">値</th>
      <td>
        <code>number</code> | <code>percentage</code>
      </td>
    </tr>
    <tr>
      <th scope="row">デフォルト値</th>
      <td><code>0</code></td>
    </tr>
    <tr>
      <th scope="row">アニメーション</th>
      <td>可</td>
    </tr>
  </tbody>
</table>

### 成分転送関数

> [!NOTE]
> `type` が `gamma` に設定されている場合にのみ適用され、`identity`、`table`、`discrete`、`linear` では無視されます。

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">値</th>
      <td>
        <code>number</code>
      </td>
    </tr>
    <tr>
      <th scope="row">デフォルト値</th>
      <td><code>0</code></td>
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

- {{SVGElement("stop")}}
- {{SVGElement("feComponentTransfer")}}
- {{SVGElement("feFuncR")}}
- {{SVGElement("feFuncG")}}
- {{SVGElement("feFuncB")}}
- {{SVGElement("feFuncA")}}

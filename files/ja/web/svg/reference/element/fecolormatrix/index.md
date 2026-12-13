---
title: <feColorMatrix>
slug: Web/SVG/Reference/Element/feColorMatrix
l10n:
  sourceCommit: 22e5d6f90b94be456957fd055503e6014d173cc5
---

**`<feColorMatrix>`** は [SVG](/ja/docs/Web/SVG) のフィルター要素で、変換行列に基づいて色を変化させます。すべてのピクセルの色値 `[R,G,B,A]` と 5 × 5 の色変換行列との[行列乗算](https://ja.wikipedia.org/wiki/行列の乗法)を行い、新しい色値 `[R',G',B',A']` を生成します。

> [!NOTE]
> プライム記号 **`'`** は、数学で変換結果を表すために使用されます。

```plain
| R' |     | r1 r2 r3 r4 r5 |   | R |
| G' |     | g1 g2 g3 g4 g5 |   | G |
| B' |  =  | b1 b2 b3 b4 b5 | * | B |
| A' |     | a1 a2 a3 a4 a5 |   | A |
| 1  |     | 0  0  0  0  1  |   | 1 |
```

簡略化すると、新しいピクセルの各色チャンネルは以下のように計算されます。最後の行は値が一定なので無視されます。

```plain
R' = r1*R + r2*G + r3*B + r4*A + r5
G' = g1*R + g2*G + g3*B + g4*A + g5
B' = b1*R + b2*G + b3*B + b4*A + b5
A' = a1*R + a2*G + a3*B + a4*A + a5
```

新しいピクセルの赤の量、すなわち `R'` に注目すると下記のようになります。

これは以下の値の合計です。

- 旧ピクセルの赤成分 `R` の `r1` 倍
- 旧ピクセルの緑成分 `G` の `r2` 倍
- 旧ピクセルの青成分 `B` の `r3` 倍
- 旧ピクセルのアルファ成分 `A` の `r4` 倍
- 加算値 `r5`

これらの係数には任意の実数を指定できますが、最終的な **R'** は 0 ～ 1 の範囲に収められます。**G'**、**B'**、**A'** についても同様です。

```plain
R'      =      r1 * R      +        r2 * G      +       r3 * B      +       r4 * A       +       r5
新しい赤 = [ r1 * 旧ピクセルの赤 ] + [ r2 * 旧ピクセルの緑 ] + [ r3 * 旧ピクセルの青 ] + [ r4 * 旧ピクセルのアルファ ] + [ r5 の加算値 ]
```

例えば、真っ黒な画像をより赤くしたい場合は、 `r5` を正の実数 _x_ とすれば、新しい画像の各画素の赤さを _x_ だけ増加させます。

**恒等行列** は次のようになります。

```plain
     R G B A W
R' | 1 0 0 0 0 |
G' | 0 1 0 0 0 |
B' | 0 0 1 0 0 |
A' | 0 0 0 1 0 |
```

この中では、新しい値はすべて古い値のちょうど 1 倍の値であり、それ以外は何も加えられていません。ここから行列の操作を始めることをお勧めします。

他のフィルタープリミティブと同様に、デフォルトでは色成分を `linearRGB` {{glossary("color space", "色空間")}}で処理します。{{svgattr("color-interpolation-filters")}} を使用すると、代わりに `sRGB` を使用できます。

## 使用コンテキスト

{{svginfo}}

## 属性

### グローバル属性

- [コア属性](/ja/docs/Web/SVG/Reference/Attribute#コア属性)
- [イベント属性](/ja/docs/Web/SVG/Reference/Attribute#イベント属性)

### 特有の属性

- {{SVGAttr("in")}}
- {{SVGAttr("type")}}: 値には、`matrix`、`saturate`、`hueRotate`、および `luminanceToAlpha` が指定できます。
- {{SVGAttr("values")}}: `type` 属性で設定した行列型の値です。
- [フィルタープリミティブ属性](/ja/docs/Web/SVG/Reference/Attribute#filter_primitive_attributes_presentation_attributes): {{SVGAttr("x")}}, {{SVGAttr("y")}}, {{SVGAttr("width")}}, {{SVGAttr("height")}}, {{SVGAttr("result")}}

## DOM インターフェイス

この要素は {{domxref("SVGFEColorMatrixElement")}} インターフェイスを実装しています。

## 例

### SVG

```html
<svg
  width="100%"
  height="100%"
  viewBox="0 0 150 500"
  preserveAspectRatio="xMidYMid meet"
  xmlns="http://www.w3.org/2000/svg"
  xmlns:xlink="http://www.w3.org/1999/xlink">
  <!-- 参照用 -->
  <defs>
    <g id="circles">
      <circle cx="30" cy="30" r="20" fill="blue" fill-opacity="0.5" />
      <circle cx="20" cy="50" r="20" fill="green" fill-opacity="0.5" />
      <circle cx="40" cy="50" r="20" fill="red" fill-opacity="0.5" />
    </g>
  </defs>
  <use href="#circles" />
  <text x="70" y="50">参照</text>

  <!-- 恒等行列 -->
  <filter id="colorMeTheSame">
    <feColorMatrix
      in="SourceGraphic"
      type="matrix"
      values="1 0 0 0 0
              0 1 0 0 0
              0 0 1 0 0
              0 0 0 1 0" />
  </filter>
  <use
    href="#circles"
    transform="translate(0 70)"
    filter="url(#colorMeTheSame)" />
  <text x="70" y="120">恒等行列</text>

  <!-- RGB を組み合わせて緑成分へ -->
  <filter id="colorMeGreen">
    <feColorMatrix
      in="SourceGraphic"
      type="matrix"
      values="0 0 0 0 0
              1 1 1 1 0
              0 0 0 0 0
              0 0 0 1 0" />
  </filter>
  <use
    href="#circles"
    transform="translate(0 140)"
    filter="url(#colorMeGreen)" />
  <text x="70" y="190">RGB を緑成分へ</text>

  <!-- 彩度 -->
  <filter id="colorMeSaturate">
    <feColorMatrix in="SourceGraphic" type="saturate" values="0.2" />
  </filter>
  <use
    href="#circles"
    transform="translate(0 210)"
    filter="url(#colorMeSaturate)" />
  <text x="70" y="260">彩度</text>

  <!-- 色相回転 -->
  <filter id="colorMeHueRotate">
    <feColorMatrix in="SourceGraphic" type="hueRotate" values="180" />
  </filter>
  <use
    href="#circles"
    transform="translate(0 280)"
    filter="url(#colorMeHueRotate)" />
  <text x="70" y="330">色相回転</text>

  <!-- 明度をアルファ値へ -->
  <filter id="colorMeLTA">
    <feColorMatrix in="SourceGraphic" type="luminanceToAlpha" />
  </filter>
  <use href="#circles" transform="translate(0 350)" filter="url(#colorMeLTA)" />
  <text x="70" y="400">明度をアルファ値へ</text>
</svg>
```

### 結果

{{EmbedLiveSample("Example", "100%", "700")}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [SVG フィルタープリミティブ属性](/ja/docs/Web/SVG/Reference/Attribute#フィルタープリミティブ属性（プレゼンテーション属性）)
- {{SVGElement("filter")}}
- {{SVGElement("animate")}}
- {{SVGElement("set")}}
- {{SVGElement("feBlend")}}
- {{SVGElement("feComponentTransfer")}}
- {{SVGElement("feComposite")}}
- {{SVGElement("feConvolveMatrix")}}
- {{SVGElement("feDiffuseLighting")}}
- {{SVGElement("feDisplacementMap")}}
- {{SVGElement("feFlood")}}
- {{SVGElement("feGaussianBlur")}}
- {{SVGElement("feImage")}}
- {{SVGElement("feMerge")}}
- {{SVGElement("feMorphology")}}
- {{SVGElement("feOffset")}}
- {{SVGElement("feSpecularLighting")}}
- {{SVGElement("feTile")}}
- {{SVGElement("feTurbulence")}}
- [SVG チュートリアル: フィルター効果](/ja/docs/Web/SVG/Tutorials/SVG_from_scratch/Filter_effects)

---
title: "`<angle>` データ型"
short-title: <angle>
slug: Web/CSS/Reference/Values/angle
l10n:
  sourceCommit: d5b923bd7b03aedd6a6e980ce8b5c9dd8a6dc712
---

**`<angle>`** は [CSS](/ja/docs/Web/CSS) の[データ型](/ja/docs/Web/CSS/Reference/Values/Data_types)で、度、グラード、ラジアン、周の値で表される角度を表します。

{{InteractiveExample("CSS デモ: &lt;angle&gt;")}}

```css interactive-example-choice
transform: rotate(45deg);
```

```css interactive-example-choice
transform: rotate(3.1416rad);
```

```css interactive-example-choice
transform: rotate(-50grad);
```

```css interactive-example-choice
transform: rotate(1.75turn);
```

```html interactive-example
<section class="default-example" id="default-example">
  <div class="transition-all" id="example-element">
    このボックスは様々な角度に回転できます。
  </div>
</section>
```

```css interactive-example
#example-element {
  background-color: #0118f3;
  padding: 0.75em;
  width: 180px;
  height: 120px;
  color: white;
}
```

## 関連するプロパティ、関数、アットルール記述子

このデータ型は、次の CSS プロパティの値として使用できます。

- {{cssxref("font")}}
- {{cssxref("font-style")}}
- {{cssxref("image-orientation")}}
- {{cssxref("offset")}}
- {{cssxref("offset-rotate")}}
- {{cssxref("rotate")}}

このデータ型は、次の CSS 関数の引数としても使用できます。

- {{cssxref("conic-gradient()")}}
- {{cssxref("hsl()")}}
- {{cssxref("hue-rotate()")}}
- {{cssxref("hwb()")}}
- {{cssxref("lch()")}}
- {{cssxref("linear-gradient()")}}
- {{cssxref("oklch()")}}
- {{cssxref("ray()")}}
- {{cssxref("repeating-conic-gradient()")}}
- {{cssxref("repeating-linear-gradient()")}}
- {{cssxref("rotate()")}}
- {{cssxref("rotate3d()")}}
- {{cssxref("rotateX()")}}
- {{cssxref("rotateY()")}}
- {{cssxref("rotateZ()")}}
- {{cssxref("shape()")}}
- {{cssxref("skew()")}}
- {{cssxref("skewX()")}}
- {{cssxref("skewY()")}}

このデータ型は、次の CSS アットルール記述子の値としても使用できます。

- {{cssxref("@font-face/font-style", "@font-face { font-style }")}}

## 構文

角度の値は `<dimension>` 値で、以下の[単位](/ja/docs/Web/CSS/Guides/Values_and_units)で表されます。

- `deg`
  - : 角度を[度数法 (度)](<https://ja.wikipedia.org/wiki/%E5%BA%A6_(%E8%A7%92%E5%BA%A6)>) で表します。円一周は `360deg` です。
- `grad`
  - : 角度を[グラード](<https://ja.wikipedia.org/wiki/%E3%82%B0%E3%83%A9%E3%83%BC%E3%83%89_(%E5%8D%98%E4%BD%8D)>)で表します。円一周は `400grad` です。
- `rad`
  - : 角度を[弧度法 (ラジアン)](https://ja.wikipedia.org/wiki/%E3%83%A9%E3%82%B8%E3%82%A2%E3%83%B3) で表します。円一周は 2π ラジアンで、およそ `6.2832rad` です。`1rad` は 180/π 度です。
- `turn`
  - : 角度を回転数で表します。円一周は `1turn` です。

## 解説

`<angle>` データ型は、1 つの {{cssxref("&lt;number&gt;")}} とそれに続く上記の単位の 1 つから成ります。他のすべての寸法値と同様に、単位と数値の間に空白は置きません。

```css
/* 度 */
0deg
14.23deg
360deg

/* グラード */
0grad
-100grad
38.8grad
400grad

/* ラジアン */
0rad
1.0708rad
6.2832rad

/* 回転数 */
0turn
0.25turn
-1.2turn
1turn
```

一部の古い用法では単位なしの `0` が許容されますが、ゼロ値にも必ず単位を付けてください（例: `0deg`、`0grad`、`0rad`、`0turn`）。

角度の前には、任意で単一の `+` または `-` 符号を付けられます。正の値は時計回り、負の値は反時計回りの角度を表します。角度は一般に等価な複数の値で表すことができます。例えば、`90deg` は `-270deg` と、`1turn` は `4turn` とそれぞれ等価です。ただし、`<angle>` 値をアニメーションまたはトランジションさせる場合、一般に等価な値でも効果が大きく異なることがあります。例えば、要素を `90deg` から `90deg` へ回転させてもトランジションは発生しませんが、一般に等価な `90deg` と `-270deg` の間でアニメーションすると一回転します。

## 例

### 時計回りに直角を設定

<table class="standard-table">
  <tbody>
    <tr>
      <td><img class="default internal" src="angle90.png" alt="円に沿って時計回りに 90 度回転し、一番上の点から一番右の点に移動することを示す図。" /></td>
      <td><code>90deg = 100grad = 0.25turn ≈ 1.5708rad</code></td>
    </tr>
  </tbody>
</table>

### 平角を設定

<table class="standard-table">
  <tbody>
    <tr>
      <td><img class="default internal" src="angle180.png" alt="円に沿って時計回りに 180 度回転し、最上点から最下点へと移動する様子を表した図。" /></td>
      <td><code>180deg = 200grad = 0.5turn ≈ 3.1416rad</code></td>
    </tr>
  </tbody>
</table>

### 反時計回りに直角を設定

<table class="standard-table">
  <tbody>
    <tr>
      <td><img class="default internal" src="angleminus90.png" alt="円に沿って反時計回りに 90 度回転し、一番上の点から一番左の点に移動することを示す図。" /></td>
      <td><code>-90deg = -100grad = -0.25turn ≈ -1.5708rad</code></td>
    </tr>
  </tbody>
</table>

### 0 度を設定

<table class="standard-table">
  <tbody>
    <tr>
      <td><img class="default internal" src="angle0.png" alt="0 度回転を示す図。動きはありません。" /></td>
      <td><code>0deg = 0grad = 0turn = 0rad</code></td>
    </tr>
  </tbody>
</table>

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [CSS データ型](/ja/docs/Web/CSS/Reference/Values/Data_types)
- {{cssxref("gradient")}} 型
- [CSS グラデーションの使用](/ja/docs/Web/CSS/Guides/Images/Using_gradients)
- CSS 回転変換: [`rotate()`](/ja/docs/Web/CSS/Reference/Values/transform-function/rotate), {{cssxref("transform-function/rotate3d")}}, [`rotateX()`](/ja/docs/Web/CSS/Reference/Values/transform-function/rotateX), [`rotateY()`](/ja/docs/Web/CSS/Reference/Values/transform-function/rotateY), [`rotateZ()`](/ja/docs/Web/CSS/Reference/Values/transform-function/rotateZ)
- [CSS 変換の使用](/ja/docs/Web/CSS/Guides/Transforms/Using)
- [CSS 変換モジュール](/ja/docs/Web/CSS/Guides/Transforms)
- [CSS の値と単位モジュール](/ja/docs/Web/CSS/Guides/Values_and_units)

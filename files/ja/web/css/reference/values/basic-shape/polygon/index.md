---
title: "`polygon()` 関数"
short-title: polygon()
slug: Web/CSS/Reference/Values/basic-shape/polygon
l10n:
  sourceCommit: 6edb918a9e6bd17858d48dcfa5d76aa5ed5b9659
---

**`polygon()`** は [CSS](/ja/docs/Web/CSS) の関数で、{{cssxref("basic-shape")}} [データ型](/ja/docs/Web/CSS/Reference/Values/Data_types)の一つです。[多角形](https://ja.wikipedia.org/wiki/多角形)を描画するために使用します。1 つ以上の座標のペアを指定し、それぞれが図形の頂点を表します。

{{InteractiveExample("CSS デモ: polygon()")}}

```css interactive-example-choice
clip-path: polygon(
  0% 20%,
  60% 20%,
  60% 0%,
  100% 50%,
  60% 100%,
  60% 80%,
  0% 80%
);
```

```css interactive-example-choice
clip-path: polygon(50% 0%, 100% 50%, 50% 100%, 0% 50%);
```

```html interactive-example
<section class="default-example" id="default-example">
  <div class="transition-all" id="example-element"></div>
</section>
```

```css interactive-example
#default-example {
  background: #ffee99;
}

#example-element {
  background: linear-gradient(to bottom right, #ff5522, #0055ff);
  width: 100%;
  height: 100%;
}
```

## 構文

```css-nolint
/* 座標リスト */
polygon(50% 2.4%, 34.5% 33.8%, 0% 38.8%, 25% 63.1%, 19.1% 97.6%)
polygon(0px 0px, 200px 100px, 0px 200px)
polygon(0% 0px, 100% 100px, 0px 100%)
polygon(0 0, 50% 1rem, 100% 2vw, calc(100% - 20px) 100%, 0 100%)

/* 塗りつぶしルールや round 値（またはその両方）を含む座標リスト */
polygon(nonzero, 0% 0%, 50% 50%, 0% 100%)
polygon(round 20px, 0% 0%, 50% 50%, 0% 100%)
polygon(evenodd round 2em, 0% 0%, 50% 50%, 0% 100%)
```

### 引数

`polygon()` 関数では、多角形の外観を変更する値を含む最初の引数を省略できます。この引数には {{SVGAttr("fill-rule")}} キーワード、`round` キーワードと {{cssxref("length")}} 値の組み合わせ、またはその両方を含めます。最初の引数に含める値は空白で区切ります。それ以降の引数はカンマ区切りで指定し、それぞれが {{cssxref("length-percentage")}} 値による x/y 座標ペアです。各ペアの値は空白で区切ります。

- [`<fill-rule>`](/ja/docs/Web/SVG/Reference/Attribute/fill-rule) {{optional_inline}}
  - : `nonzero`（デフォルト）または `evenodd` のキーワードです。多角形を塗りつぶすアルゴリズムを指定します。

- `round <length>` {{optional_inline}}
  - : `round` キーワードは多角形の角を丸めることを指定し、続く {{cssxref("length")}} 値は角の半径を指定します。

- {{cssxref("length-percentage")}}
  - : 多角形の各頂点（点）は、空白で区切った 2 つの `<length-percentage>` 値で表します。この値は、シェイプの[参照ボックス](/ja/docs/Web/CSS/Guides/Shapes/Using_shape-outside#参照ボックス)に対する頂点の x/y 座標を定義します。

### 返値

{{cssxref("basic-shape")}} 値です。

## 解説

`polygon()` 関数では、頂点（点）の x/y 座標を {{cssxref("length-percentage")}} のペアとしてカンマ区切りで指定すると、ほとんどの図形を作成できます。

<code>polygon(x<sub>1</sub> y<sub>1</sub>, x<sub>2</sub> y<sub>2</sub>, x<sub>3</sub> y<sub>3</sub>, x<sub>4</sub> y<sub>4</sub>, x<sub>n</sub> y<sub>n</sub>)</code>

`polygon()` 関数の値は 1 点だけでも有効ですが、シェイプ（三角形など）を作成するには少なくとも 3 点必要です。指定できる点の数に上限はありません。関数内で指定した順に点を結び、最後の点と最初の点を結ぶ線を自動的に描画してシェイプを閉じます。

たとえば、三角形の座標は次のように定義できます。

| 軸  | 点 1 | 点 2 | 点 3 |
| --- | ---- | ---- | ---- |
| x   | 0%   | 100% | 100% |
| y   | 0%   | 0%   | 100% |

これらの座標を `polygon()` 関数で CSS の {{cssxref("clip-path")}} プロパティに適用すると、次のようになります。

```css
clip-path: polygon(0% 0%, 100% 0%, 100% 100%);
```

このコードは、親コンテナーの面積の半分を覆う三角形を作成します。四隅のうち 3 つ、つまり左上 (`0% 0%`)、右上 (`100% 0%`)、右下 (`100% 100%`) の座標を指定しています。幅と高さがそれぞれ 200px で、緑色の背景を持つコンテナーを想定します。

```html hidden live-sample___basic
<div class="box"></div>
```

```css hidden live-sample___basic
.box {
  width: 200px;
  height: 200px;
  background-color: green;
  clip-path: polygon(0% 0%, 100% 0%, 100% 100%);
}
```

{{EmbedLiveSample("basic", '100%', 200)}}

### 点の順序による効果

点を定義する順序によって図形が変わることがあります。たとえば、以下の 2 つの `clip-path` 宣言は、どちらもコンテナーの 4 つの角の X/Y 座標ペアを `polygon()` 関数で指定していますが、その順序が異なります。

```css
clip-path: polygon(0% 0%, 100% 0%, 100% 100%, 0% 100%);
clip-path: polygon(0% 0%, 100% 0%, 0% 100%, 100% 100%);
```

```html hidden live-sample___different-order
<div class="box"></div>
<div class="box box2"></div>
```

```css hidden live-sample___different-order
body {
  display: flex;
  gap: 20px;
}

.box {
  width: 200px;
  height: 200px;
  background-color: purple;
  clip-path: polygon(0% 0%, 100% 0%, 100% 100%, 0% 100%);
}

.box2 {
  clip-path: polygon(0% 0%, 100% 0%, 0% 100%, 100% 100%);
}
```

最初の関数は正方形を描き、2 つ目は砂時計の形を描きます。

{{EmbedLiveSample("different-order", '100%', 200)}}

### 多角形の修飾子の指定

`polygon()` 関数では、生成されるシェイプの描画を変更する最初の引数を省略できます。この引数には、次のどちらか、または両方を空白で区切って含めます。

- [`<fill-rule>`](/ja/docs/Web/SVG/Reference/Attribute/fill-rule) キーワード: `nonzero`（デフォルト）または `evenodd`。多角形を塗りつぶすアルゴリズムを指定します。座標値の間に引かれる線が重なり合う場合にのみ効果があります。
- `round` キーワードと {{cssxref("length")}} 値の組み合わせ: 多角形の角を丸めることを指定し、`<length>` 値で角の半径を指定します。

たとえば、前述の三角形に角丸を追加できます。

```css
clip-path: polygon(round 20px, 0% 0%, 100% 0%, 100% 100%);
```

```html hidden live-sample___basic-rounded
<div class="box"></div>
```

```css hidden live-sample___basic-rounded
.box {
  width: 200px;
  height: 200px;
  background-color: green;
  clip-path: polygon(round 20px, 0% 0%, 100% 0%, 100% 100%);
}
```

同じ三角形ですが、角の半径が `20px` の角丸になります。

{{EmbedLiveSample("basic-rounded", '100%', 200)}}

> [!NOTE]
> どの場合も、角の半径はどの線分の長さに対してもその半分を超えないように制限されます。最大半径は、角を形成する 2 つの線分それぞれについて `tan(corner-angle / 2) * (segment-length / 2)` を計算し、その小さい方に制限されます。詳しくは[仕様書](https://drafts.csswg.org/css-shapes-1/#funcdef-basic-shape-polygon)を参照してください。

## 形式文法

{{csssyntax}}

## 例

### 三角形の作成

この例では、3 点の座標を定義して三角形を形成します。

#### HTML

```html live-sample___triangle
<div class="triangle"></div>
```

#### CSS

```css live-sample___triangle
.triangle {
  width: 400px;
  height: 400px;
  background-color: magenta;
  clip-path: polygon(100% 0%, 50% 50%, 100% 100%);
}
```

#### 結果

{{EmbedLiveSample("triangle", '100%', 400)}}

三角形の座標は、コンテナーの右上隅 (`100% 0%`)、中心点 (`50% 50%`)、右下隅 (`100% 100%`) です。

### 角を丸めた星形の作成

この例では、星形を作成し、`round` キーワードで角を丸めます。

#### HTML

```html live-sample___star
<div class="star"></div>
```

#### CSS

```css live-sample___star
.star {
  width: 400px;
  height: 400px;
  background-color: hotpink;
  clip-path: polygon(
    round 20px,
    50% 5%,
    60.85% 27.48%,
    85.22% 21.99%,
    74.38% 44.44%,
    93.88% 60.01%,
    69.57% 65.56%,
    69.53% 90.55%,
    50% 75%,
    30.47% 90.55%,
    30.43% 65.56%,
    6.12% 60.01%,
    25.62% 44.44%,
    14.78% 21.99%,
    39.15% 27.48%
  );
}
```

```css hidden live-sample___basic-rounded live-sample___star
@supports not (clip-path: polygon(round 20px, 0% 0%, 100% 0%, 100% 100%)) {
  body::before {
    font-family: sans-serif;
    content: "このブラウザーは polygon() 関数の round キーワードに対応していません。";
    background-color: wheat;
    padding: 1rem 0;
    text-align: center;

    z-index: 1;
    position: fixed;
    inset: 40% 0 auto;
  }
}
```

#### 結果

{{EmbedLiveSample("star", '100%', 400)}}

### `shape-outside` 用の多角形の設定

この例では、{{cssxref("shape-outside")}} プロパティを使用して、テキストが沿う図形を作成しています。

```html-nolint live-sample___shape-outside
<div class="box">
  <div class="shape"></div>
  <p>
    1782 年 11 月のある夜、伝えられるところによれば、フランスの小さな町アノネーで 2 人の兄弟が冬の暖炉のそばに座り、炉から立ち上る灰色の煙の渦が広い煙突をくねくねと登っていくのを見ていた。2 人の名前はステファンおよびジョセフ・モンゴルフィエ、職業は紙漉き職人で、思慮深く、あらゆる科学的知識や新しい発見に深い関心を持っていた。それが記念すべき夜であったことを証明するように、その夜以前にも、何億人もの人々が、その事実から特別なインスピレーションを得ることなく、焚き火の煙が立ち昇るのを眺めていた。
  </p>
</div>
```

```css live-sample___shape-outside
.box {
  width: 250px;
}

.shape {
  float: left;
  shape-outside: polygon(
    0 5%,
    15% 12%,
    30% 15%,
    40% 26%,
    45% 35%,
    45% 45%,
    40% 55%,
    10% 90%,
    10% 98%,
    8% 100%,
    0 100%
  );
  width: 300px;
  height: 320px;
}

p {
  font-size: 0.9rem;
}
```

{{EmbedLiveSample("shape-outside", '100%', 400)}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- このデータ型を使用するプロパティ: {{cssxref("border-shape")}}, {{cssxref("clip-path")}}, {{cssxref("shape-outside")}}
- [基本シェイプのガイド](/ja/docs/Web/CSS/Guides/Shapes/Using_shape-outside)

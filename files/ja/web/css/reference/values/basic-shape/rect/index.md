---
title: "`rect()` 関数"
short-title: rect()
slug: Web/CSS/Reference/Values/basic-shape/rect
l10n:
  sourceCommit: 7cabe7010a0ccfcf587ddac1571963eba102090d
---

**`rect()`** は [CSS](/ja/docs/Web/CSS) 関数で、包含ブロックの上端と左端からの距離を指定して矩形を作成します。{{cssxref("basic-shape")}} [データ型](/ja/docs/Web/CSS/Reference/Values/Data_types)に属する基本シェイプ関数です。CSS の {{cssxref("offset-path")}} では要素が移動する矩形のパスを作成し、{{cssxref("clip-path")}} ではクリッピング領域の形状を定義し、{{cssxref("border-shape")}} では要素の境界線の形状を定義できます。

## 構文

```css
offset-path: rect(0 1% auto 3% round 0 1px);
clip-path: rect(50px 70px 80% 20%);
border-shape: rect(10px 500px 130px 20px round 20px);
```

### 値

内側の矩形は、上端のオフセットから時計回りに 4 つのオフセット値を指定して定義します。角を丸めるには、オプションで `round` キーワードと `border-radius` 引数を続けます。各オフセット値には `<length>`、`<percentage>`、またはキーワード `auto` を指定できます。

- `<length-percentage>`
  - : 矩形の上、右、下、左の各辺と、包含ブロックの上端または左端との距離を {{cssxref("&lt;length-percentage&gt;")}} 値で指定します。最初の値（上端）と 3 つ目の値（下端）は包含ブロックの上端から測り、2 つ目（右端）と 4 つ目（左端）は左端から測ります。2 つ目（右端）と 3 つ目（下端）の値は、それぞれ 4 つ目（左端）と最初の値（上端）によって制限されます。これにより、下端が上端を越えたり、右端が左端を越えたりするのを防ぎます。例えば、`rect(10px 0 0 20px)` は `rect(10px 20px 10px 20px)` に制限されます。

- `auto`
  - : この値を指定した辺を、包含ブロックの対応する辺と一致させます。最初（上端）または 4 つ目（左端）に `auto` を指定すると `0`、2 つ目（右端）または 3 つ目（下端）に指定すると `100%` として扱われます。

- `round <'border-radius'>`
  - : {{cssxref("border-radius")}} 一括指定プロパティと同じ構文で、矩形の角の丸みの半径を指定します。この引数は省略可能です。

## 形式文法

{{CSSSyntax}}

## 例

### `rect()` による `offset-path` の作成

この例では、{{cssxref("offset-path")}} プロパティで `rect()` 関数を使用し、要素（ここでは赤いボックス）が移動するパスの形状を定義しています。`rect()` 関数の値を変えた 3 つのケースを示します。ボックス内の矢印は右端を指しています。

```html
<div class="container">
  矩形パス 1
  <div class="path rect-path-1">→</div>
</div>
<div class="container">
  矩形パス 2
  <div class="path rect-path-2">→</div>
</div>
<div class="container">
  矩形パス 3
  <div class="path rect-path-3">→</div>
</div>
```

```css
.container {
  position: relative;
  display: inline-block;
  width: 200px;
  height: 200px;
  border: 1px solid black;
  margin: 15px;
  text-align: center;
}

.path {
  width: 40px;
  height: 40px;
  background-color: red;
  position: absolute;
  animation: move 10s linear infinite;
}

.rect-path-1 {
  offset-path: rect(50px 150px 200px 50px round 20%);
}

.rect-path-2 {
  offset-path: rect(50px auto 200px 50px round 20%);
}

.rect-path-3 {
  offset-path: rect(50px auto 200px auto);
}

@keyframes move {
  0% {
    offset-distance: 0%;
  }
  100% {
    offset-distance: 100%;
  }
}
```

#### 結果

{{EmbedLiveSample("creating_offset-path_using_rect", "100%", 400)}}

- パス 1 の矩形は、包含ブロックの各辺（上、右、下、左）からの距離を指定します。上端と下端の値は包含ブロックの上端から、右端と左端の値は左端からの距離です。さらに、角は半径 `20%` で丸められるため、赤いボックスはパスに沿って移動するとき角丸に沿います。ボックス内の矢印が矩形パスの角のカーブに沿っていることに注目してください。
- パス 2 の矩形もパス 1 と同様ですが、右端の値が `auto` で `100%` と同じです。これにより矩形の右端は包含ブロックの右端と一致し、パス 1 より幅広になります。
- パス 3 では左右の辺の値に `auto` を指定し、`round <'border-radius'>` 引数を省略しています。そのため矩形の幅は包含ブロックと同じになり、パス 1 やパス 2 のような角丸ではなく、角が丸くない矩形になります。このボックス内の矢印が角でどのように動くかに注目してください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{cssxref("basic-shape/inset","inset()")}} 関数
- {{cssxref("basic-shape/xywh","xywh()")}} 関数
- {{cssxref("border-shape")}} プロパティ
- {{cssxref("clip-path")}} プロパティ
- {{cssxref("offset-path")}} プロパティ
- {{cssxref("basic-shape")}} データ型
- [CSS シェイプ](/ja/docs/Web/CSS/Guides/Shapes)モジュール
- [基本シェイプのガイド](/ja/docs/Web/CSS/Guides/Shapes/Using_shape-outside)

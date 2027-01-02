---
title: "`xywh()` 関数"
short-title: xywh()
slug: Web/CSS/Reference/Values/basic-shape/xywh
l10n:
  sourceCommit: cd0970bc03cf30a9a8089954cc542a17dbe9eba3
---

**`xywh()`** は [CSS](/ja/docs/Web/CSS) 関数で、包含ブロックの左端 (`x`) と上端 (`y`) からの距離、および矩形の幅 (`w`) と高さ (`h`) を指定して矩形を作成します。{{cssxref("basic-shape")}} [データ型](/ja/docs/Web/CSS/Reference/Values/Data_types)に属する基本シェイプ関数です。CSS の {{cssxref("offset-path")}} では要素が移動する矩形のパスを作成し、{{cssxref("clip-path")}} ではクリッピング領域の形状を定義し、{{cssxref("border-shape")}} では要素の境界線の形状を定義できます。

## 構文

```css
offset-path: xywh(0 1% 2px 3% round 0 1px 2% 3px);
clip-path: xywh(1px 2% 3px 4em round 0 1% 2px 3em);
border-shape: xywh(5% 5% 90% 90% round 20px);
```

### 値

- `<length-percentage>`
  - : 矩形の `x` 座標と `y` 座標の {{cssxref("&lt;length-percentage&gt;")}} 値を指定します。
- `<length-percentage [0,∞]>`
  - : 矩形の幅と高さを、非負の {{cssxref("&lt;length-percentage&gt;")}} 値で指定します。最小値は 0 であり、最大値に制限はありません。
- `round <'border-radius'>`
  - : {{cssxref("border-radius")}} 一括指定プロパティと同じ構文で、矩形の角の丸みの半径を指定します。この引数は省略可能です。

## 形式文法

{{CSSSyntax}}

## 例

### `xywh()` による `offset-path` の作成

下記の例では、{{cssxref("offset-path")}} プロパティで `xywh()` 関数を使用し、要素（ここではマゼンタのボックス）が移動するパスの形状を定義しています。`xywh()` 関数の値を変えた 2 つのケースを示します。ボックス内の矢印は右端を指しています。

```html
<div class="container">
  矩形のパス 1
  <div class="path xywh-path-1">→</div>
</div>
<div class="container">
  矩形のパス 2
  <div class="path xywh-path-2">→</div>
</div>
```

```css
.container {
  position: relative;
  display: inline-block;
  width: 200px;
  height: 200px;
  border: 1px solid black;
  margin: 30px;
  text-align: center;
}

.path {
  width: 50px;
  height: 50px;
  position: absolute;
  background-color: magenta;
  animation: move 10s linear infinite;
}

.xywh-path-1 {
  offset-path: xywh(20px 20px 100% 100% round 10%);
}

.xywh-path-2 {
  offset-path: xywh(20px 30% 150% 200%);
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

{{EmbedLiveSample("Creating offset-path using xywh", "100%", 600)}}

- パス 1 の矩形は、包含ブロックの左端と上端から `20px` ずつずらされています。この矩形の幅は包含ブロックの幅の `100%`、高さは包含ブロックの高さの `100%` です。ボックス内の矢印が、矩形パスの角で `round 10%` によって定義される `10%` の曲線に沿っていることに注目してください。
- `xywh()` の幅と高さには上限がないため、パス 2 の矩形では高さを `200%` に設定すると、包含ブロックの 2 倍の高さになります。`round <'border-radius'>` を指定しない場合に、ボックス内の矢印が角でどのように動くかに注目してください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{cssxref("basic-shape/inset","inset()")}} 関数
- {{cssxref("basic-shape/rect","rect()")}} 関数
- {{cssxref("border-shape")}} プロパティ
- {{cssxref("clip-path")}} プロパティ
- {{cssxref("offset-path")}} プロパティ
- {{cssxref("basic-shape")}} データ型
- [CSS シェイプ](/ja/docs/Web/CSS/Guides/Shapes)モジュール
- [基本シェイプのガイド](/ja/docs/Web/CSS/Guides/Shapes/Using_shape-outside)

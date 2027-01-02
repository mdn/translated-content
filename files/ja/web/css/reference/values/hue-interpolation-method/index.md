---
title: "`<hue-interpolation-method>` データ型"
short-title: <hue-interpolation-method>
slug: Web/CSS/Reference/Values/hue-interpolation-method
l10n:
  sourceCommit: 42994d9657fd9771d5c45579521d947ba5babc05
---

**`<hue-interpolation-method>`** は [CSS](/ja/docs/Web/CSS) の[データ型](/ja/docs/Web/CSS/Reference/Values/Data_types)で、{{cssxref("hue")}} 値間の補間に用いるアルゴリズムを表します。

## 関連するプロパティと関数

このデータ型は、次の CSS プロパティの値として使用できます。

- {{cssxref("color-interpolation")}}

また、次の CSS 関数の引数としても使用できます。

- {{cssxref("color-mix()")}}
- {{cssxref("conic-gradient()")}}
- {{cssxref("linear-gradient()")}}
- {{cssxref("font-palette/palette-mix","palette-mix()")}}
- {{cssxref("radial-gradient()")}}
- {{cssxref("repeating-conic-gradient()")}}
- {{cssxref("repeating-linear-gradient()")}}
- {{cssxref("repeating-radial-gradient()")}}

## 構文

```plain
shorter hue
longer hue
increasing hue
decreasing hue
```

### 値

このデータ型は、色相補間アルゴリズムの名前の後にリテラルトークン `hue` を続けて指定します。値は次のとおりです。

- `shorter hue`
  - : 短い方の弧を使用します。これがデフォルトです。

- `longer hue`
  - : 長い方の弧を使用します。

- `increasing hue`
  - : 時計回りの弧を使用します。

- `decreasing hue`
  - : 反時計回りの弧を使用します。

## 解説

`<hue-interpolation-method>` データ型は、{{cssxref("hue")}} 値間の補間に用いるアルゴリズムを指定します。補間方法は、色相環に基づいて 2 つの色相値の中間点を探す方法を指定します。
これは {{CSSXref("&lt;color-interpolation-method&gt;")}} データ型の成分として使用します。

`<hue-interpolation-method>` 値は、色相補間アルゴリズム名（`longer`、`shorter`、`increasing`、`decreasing` のいずれか）の後にリテラルトークン `hue` を続けて指定します。`<hue>` 値を補間する場合、色相補間アルゴリズムは [`shorter`](#shorter-hue) がデフォルトです。

### 色相アルゴリズム

任意の色相角の組は{{Glossary("color wheel", "色相環")}}上の 2 つの半径に対応し、円周を補間可能な 2 つの弧に切り分けます。どちらの弧も最初の半径で始まり、2 つ目の半径で終わりますが、一方は時計回りに、もう一方は反時計回りに進みます。

範囲 `[0deg, 360deg)` に正規化した色相角 `θ1` と `θ2` の組に対して、`θ1` から `θ2` への補間にどの弧を使用するかを決めるアルゴリズムが 4 つあります。

> [!NOTE]
> 以下の説明と図は、色相角が時計回りに増加する色相環に基づいています。角度の増加が反時計回りになる色相環もあることに注意してください。

#### `shorter hue`

`shorter hue` が指定された場合、またはデフォルトで選択された場合は、短い方の弧を使用します。この場合、2 つの半径が一致すると、弧は一点に収れんします。2 つの弧の長さが同じ場合は、次のようになります。

- `θ1 < θ2` の場合は、時計回りの弧を使用します。

- `θ1 > θ2` の場合は、反時計回りの弧を使用します。

| `θ1 = 45deg`, `θ2 = 135deg`                                 | `θ1 = 135deg`, `θ2 = 45deg`                                 |
| ----------------------------------------------------------- | ----------------------------------------------------------- |
| ![shorter、θ1 = 45deg、θ2 = 135deg](shorter_increasing.png) | ![shorter、θ1 = 135deg、θ2 = 45deg](shorter_decreasing.png) |

#### `longer hue`

`longer hue` が指定された場合は、長い方の弧を使用します。この場合、2 つの半径が一致し、`θ1 > θ2` であれば、弧は反時計回りに全周します。

2 つの弧の長さが同じ場合は、次のようになります。

- `θ1 < θ2` の場合は、時計回りの弧を使用します。
- `θ1 > θ2` の場合は、反時計回りの弧を使用します。

| `θ1 = 45deg`, `θ2 = 135deg`                               | `θ1 = 135deg`, `θ2 = 45deg`                               |
| --------------------------------------------------------- | --------------------------------------------------------- |
| ![longer、θ1 = 45deg、θ2 = 135deg](longer_decreasing.png) | ![longer、θ1 = 135deg、θ2 = 45deg](longer_increasing.png) |

#### `increasing hue`

`increasing hue` が指定された場合は、時計回りの弧を使用します。この場合、2 つの半径が一致すると、弧は一点に収れんします。

| `θ1 = 45deg`, `θ2 = 135deg`                                    | `θ1 = 135deg`, `θ2 = 45deg`                                   |
| -------------------------------------------------------------- | ------------------------------------------------------------- |
| ![increasing、θ1 = 45deg、θ2 = 135deg](shorter_increasing.png) | ![increasing、θ1 = 135deg、θ2 = 45deg](longer_increasing.png) |

#### `decreasing hue`

`decreasing hue` が指定された場合は、反時計回りの弧を使用します。この場合、2 つの半径が一致すると、弧は一点に収れんします。

| `θ1 = 45deg`, `θ2 = 135deg`                                   | `θ1 = 135deg`, `θ2 = 45deg`                                    |
| ------------------------------------------------------------- | -------------------------------------------------------------- |
| ![decreasing、θ1 = 45deg、θ2 = 135deg](longer_decreasing.png) | ![decreasing、θ1 = 135deg、θ2 = 45deg](shorter_decreasing.png) |

### アルゴリズム間の等価性

選べる弧が 2 つしかないため、これらのアルゴリズムはある状況下では互いに等価です。具体的には次のとおりです。

- `0deg < θ2 - θ1 < 180deg` または `θ2 - θ1 < -180deg` ならば、`shorter` と `increasing` は等価で、`longer` と `decreasing` は等価です。
- `-180deg < θ2 - θ1 < 0deg` または `θ2 - θ1 > 180deg` ならば、`shorter` と `decreasing` は等価で、`longer` と `increasing` は等価です。

`increasing` と `decreasing` の特筆すべき特性は、トランジションやアニメーション中に色相角の差が `180deg` を通過しても、`shorter` や `longer` のように弧が反対側に切り替わらないことです。

## 形式文法

{{CSSSyntax}}

## 例

### 色相補間アルゴリズムの比較

次の例は、{{CSSXref("gradient/linear-gradient", "linear-gradient()")}} でさまざまな色相補間アルゴリズムを使用した場合の効果を示しています。

#### HTML

```html
<div class="hsl">
  <p>HSL</p>
</div>
<div class="hsl-increasing">
  <p>HSL（色相増加）</p>
</div>
<div class="hsl-decreasing">
  <p>HSL（色相減少）</p>
</div>
<div class="hsl-shorter">
  <p>HSL（短い方の弧）</p>
</div>
<div class="hsl-longer">
  <p>HSL（長い方の弧）</p>
</div>
<div class="hsl-named">
  <p>HSL（色名）</p>
</div>
<div class="hsl-named-longer">
  <p>HSL（色名、長い方の弧）</p>
</div>
```

#### CSS

```css hidden
div {
  border: 1px solid black;
  height: 50px;
  margin: 10px;
  width: 90%;
}
p {
  color: white;
  margin: 6px;
}

/* 代替スタイル */
.hsl,
.hsl-shorter,
.hsl-named {
  background: linear-gradient(
    to right,
    hsl(39 100% 50%),
    hsl(46 100% 50%),
    hsl(53 100% 50%),
    hsl(60 100% 50%)
  );
}
.hsl-increasing {
  background: linear-gradient(
    to right,
    hsl(190 100% 50%),
    hsl(225 100% 50%),
    hsl(260 100% 50%),
    hsl(295 100% 50%),
    hsl(330 100% 50%),
    hsl(365 100% 50%),
    hsl(400 100% 50%),
    hsl(435 100% 50%),
    hsl(470 100% 50%),
    hsl(505 100% 50%),
    hsl(540 100% 50%)
  );
}
.hsl-decreasing,
.hsl-longer,
.hsl-named-longer {
  background: linear-gradient(
    to right,
    hsl(399 100% 50%),
    hsl(368 100% 50%),
    hsl(337 100% 50%),
    hsl(307 100% 50%),
    hsl(276 100% 50%),
    hsl(245 100% 50%),
    hsl(214 100% 50%),
    hsl(183 100% 50%),
    hsl(152 100% 50%),
    hsl(122 100% 50%),
    hsl(91 100% 50%),
    hsl(60 100% 50%)
  );
}
```

```css
.hsl {
  background: linear-gradient(
    to right in hsl,
    hsl(39deg 100% 50%),
    hsl(60deg 100% 50%)
  );
}
.hsl-increasing {
  background: linear-gradient(
    to right in hsl increasing hue,
    hsl(190deg 100% 50%),
    hsl(180deg 100% 50%)
  );
}
.hsl-decreasing {
  background: linear-gradient(
    to right in hsl decreasing hue,
    hsl(39deg 100% 50%),
    hsl(60deg 100% 50%)
  );
}
.hsl-shorter {
  background: linear-gradient(
    to right in hsl shorter hue,
    hsl(39deg 100% 50%),
    hsl(60deg 100% 50%)
  );
}
.hsl-longer {
  background: linear-gradient(
    to right in hsl longer hue,
    hsl(39deg 100% 50%),
    hsl(60deg 100% 50%)
  );
}
.hsl-named {
  background: linear-gradient(to right in hsl, orange, yellow);
}
.hsl-named-longer {
  background: linear-gradient(to right in hsl longer hue, orange, yellow);
}
```

#### 結果

{{EmbedLiveSample("色相補間アルゴリズムの比較", "100%", 500)}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{CSSXref("&lt;color-interpolation-method&gt;")}}
- {{cssxref("hue")}} データ型

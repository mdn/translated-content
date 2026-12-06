---
title: "`<random-key>` データ型"
short-title: <random-key>
slug: Web/CSS/Reference/Values/random-key
l10n:
  sourceCommit: 8ccbb2a6a7f6df549f6e594c420051b3caa145e9
---

**`<random-key>`** は [CSS](/ja/docs/Web/CSS) の[データ型](/ja/docs/Web/CSS/Reference/Values/Data_types)で、文書内で乱数基準値（シード）を共有する方法を制御するシード値を表します。

## 関連する関数

このデータ型は、次の CSS 関数の引数として使用します。

- {{cssxref("random()")}}
- {{cssxref("random-item()")}}

## 構文

```css
/* キーワード値 */
auto
element-scoped
property-scoped
property-index-scoped

/* 固定値 */
--my-random-key
fixed 0.123

/* <dashed-ident> と組み合わせるスコープキーワード */
--random-key element-scoped
--some-random-key property-scoped
--another-random-key property-index-scoped
```

### 値

このデータ型には、次のいずれかの値を指定します。

- `auto`
  - : 独立した乱数値を生成するよう指定します。これがデフォルト値で、`element-scoped property-index-scoped` を指定するのと同等です。

- `element-scoped`
  - : 乱数キャッシュ名に要素固有の識別子を追加するよう指定します。

- `property-scoped`
  - : 乱数キャッシュ名にプロパティ固有の識別子を追加するよう指定します。

- `property-index-scoped`
  - : プロパティ名と、この値を含む関数のインデックスを乱数キャッシュ名に追加するよう指定します。

- {{cssxref("dashed-ident")}}
  - : 同じ識別子を使用するすべての要素とプロパティ間で共有される乱数キャッシュキーのカスタム名を指定します。`*-scoped` キーワードと組み合わせると、共有方法はそのキーワードで決まります。

- `fixed <number>`
  - : シード値を指定します。値は `0` 以上 `1` 未満の数値です。

## 解説

`<random-key>` データ型は、文書内のどの乱数関数がシード値を共有し、どの関数が異なる値を使うかを制御するシード値を提供します。

乱数基準値は、[乱数のシード](/ja/docs/Glossary/RNG)のように機能します。これは乱数の結果を生成するための初期値です。複数の関数が同じシードを共有すると、結果は予測可能なパターンで連動して変化します。異なる基準値を使う場合、結果は互いに完全に独立します。

`<random-key>` データ型は、乱数関数の引数として使用し、乱数基準値の共有方法を制御します。`auto`、スコープキーワード（`element-scoped`、`property-scoped`、`property-index-scoped` のいずれか）、カスタムの {{cssxref("dashed-ident")}}、`fixed <number>`、またはスコープキーワードと組み合わせた `<dashed-ident>` を指定できます。

### `auto` キーワード

`auto` はデフォルト値です。複数のコンポーネントからなる値内の各 `random()` インスタンス、異なるプロパティ、異なる要素ごとに、乱数キャッシュ名と結果が異なるようにします。これは `element-scoped property-index-scoped` を指定するのと同等です。

`<random-key>` に `auto` を指定するか省略した場合（デフォルトで `auto` になる場合）、ユーザーエージェントはプロパティ名と順序に基づく一貫したルールで、シード名（生成された値共有識別子）を自動生成します。その結果、乱数基準値が共有されることがあります。複数の乱数関数が同じシード名になり、同じ乱数基準値を使う場合もあります。

```css live-sample___auto
.a,
.b,
.c {
  width: random(auto, 10px, 200px);
  height: random(auto, 10px, 200px);
  border-color: random-item(auto, red, pink, coral, maroon, magenta);
  color: random-item(auto, red, pink, coral, maroon, magenta);
}
```

この例では、`.a`、`.b`、`.c` の各要素はプロパティごとに独立した値を取得し、プロパティ同士も互いに独立します。

{{EmbedLiveSample("Auto", "100%", 300)}}

### `element-scoped` キーワード

`element-scoped` キーワードは、要素ごとにプロパティ単位の基準値を設定します。この引数は乱数キャッシュ名に要素固有の識別子を追加します。そのため、複数のプロパティ（例: `width` と `height`）に適用すると、両方のプロパティで同じ値が使われますが、要素（例: `<div>`）ごとに異なる乱数値になります。

```html hidden live-sample___auto live-sample___element live-sample___property live-sample___both live-sample___custom
<div class="container">
  <div class="a">A</div>
  <div class="b">B</div>
  <div class="c">C</div>
</div>
```

```css live-sample___element
.a,
.b,
.c {
  width: random(element-scoped, 10px, 200px);
  height: random(element-scoped, 10px, 200px);
  border-color: random-item(element-scoped, red, pink, coral, maroon, magenta);
  color: random-item(element-scoped, red, pink, coral, maroon, magenta);
}
```

この例では、`.a`、`.b`、`.c` の各要素で `width` と `height` に同じ値が使われますが、その値は要素ごとに異なります。また、各ボックスでは枠線とテキストの色が同じになりますが、ボックスごとに色は異なります。

{{EmbedLiveSample("Element", "100%", 300)}}

### `property-scoped` キーワード

`property-scoped` キーワードは、乱数キャッシュ名にプロパティ名を追加します。そのため、複数のプロパティ（例: `width` と `height`）に適用すると、プロパティごとに異なる乱数値になりますが、同じプロパティについては要素（例: `<div>`）間で同じ値が使われます。

```css live-sample___property
.a,
.b,
.c {
  border: solid 10px;
  width: random(property-scoped, 10px, 200px);
  height: random(property-scoped, 10px, 200px);
  border-color: random-item(property-scoped, red, pink, coral, maroon, magenta);
  color: random-item(property-scoped, red, pink, coral, maroon, magenta);
}
```

この例では、`property-scoped` キーワードによって `.a`、`.b`、`.c` は同じ矩形になります。すべての要素で `width`、`height`、`border-color`、`color` に同じ値が使われますが、寸法の値と色の値は互いに独立しています。

{{EmbedLiveSample("Property", "100%", 300)}}

### `property-index-scoped` キーワード

`property-index-scoped` キーワードは、プロパティ名と、同じプロパティ値で使われるすべての乱数関数の中での `random()` 関数の位置を乱数キャッシュ名に追加します。そのため、同じ宣言内の複数のインスタンスはそれぞれ異なる乱数値を取得します。`property-index-scoped` キーワードは `property-scoped` と同様に機能しますが、一括指定プロパティ内の位置ごとに異なるシードを提供します。

`property-index-scoped` キーワードは、各位置で個別に共有する値が必要な一括指定プロパティで役立ちます。

```css live-sample___both
.a,
.b,
.c {
  border-width: random(property-index-scoped, 5px, 40px)
    random(property-index-scoped, 5px, 40px)
    random(property-index-scoped, 5px, 40px)
    random(property-index-scoped, 5px, 40px);
  border-style: random-item(
      property-index-scoped,
      dotted,
      dashed,
      solid,
      double
    )
    random-item(property-index-scoped, dotted, dashed, solid, double)
    random-item(property-index-scoped, dotted, dashed, solid, double)
    random-item(property-index-scoped, dotted, dashed, solid, double);
  border-color: random-item(
      property-index-scoped,
      red,
      pink,
      coral,
      maroon,
      magenta
    )
    random-item(property-index-scoped, red, pink, coral, maroon, magenta)
    random-item(property-index-scoped, red, pink, coral, maroon, magenta)
    random-item(property-index-scoped, red, pink, coral, maroon, magenta);
}
```

```css hidden live-sample___auto live-sample___element live-sample___property live-sample___both live-sample___custom
.container {
  display: flex;
  gap: 1em;
}
div div {
  background-color: white;
  color: black;
  font-size: 3rem;
  padding: 1em;
  border: 5px solid green;
}

@layer no-support {
  @supports not (border-color: random-item(auto, red, blue)) {
    body::before {
      content: "このブラウザーは random-item() 関数に対応していません";
      background-color: wheat;
      display: block;
      text-align: center;
      padding: 1rem 0;
      margin-bottom: 1rem;
    }
  }
}
```

3 つの要素では、上辺同士、右辺同士など、同じ側の枠線に同じ値が使われます。ただし、4 辺の枠線の値は互いに独立しています。

{{EmbedLiveSample("both", "100%", 300)}}

### カスタム識別子

シードには {{cssxref("dashed-ident")}} も指定できます。これは乱数キャッシュキーのカスタム名（例: `--my-random-key`）です。単独で使うと、同じ識別子を使うすべての要素とプロパティ間で、同じ乱数基準値が共有されます。`*-scoped` キーワードと組み合わせると、共有方法はそのキーワードで決まります。

`<dashed-ident>` を単独で使うと、基準値は文書全体で共有されます。つまり、文書内のどこで乱数関数を呼び出しても、同じ識別子を使えば同じ結果になります。例えば、異なるプロパティで同じ `--custom-name` と同じ最小値・最大値を使った `random()` 関数を指定すると、すべての関数が同じ値を返します。同様に、同じ選択肢のリストを持つ `random-item()` 関数で同じ `<dashed-ident>` を使うと、すべての関数が同じ項目を返します。

```css live-sample___custom
.a,
.b,
.c {
  border-style: solid;
  width: random(--custom-name, 50px, 200px);
  height: random(--custom-name, 50px, 200px);
  border-width: calc(random(--custom-name, 50px, 200px) / 10);
  padding: calc(random(--custom-name, 50px, 200px) / 10);
  border-color: random-item(--custom-name, red, pink, coral, maroon, magenta);
  color: random-item(--custom-name, red, pink, coral, maroon, magenta);
}
```

これにより `.a`、`.b`、`.c` は同じ正方形になります。すべての `width` と `height` が同じ値に解決され、`padding` と枠線の幅はその値の `10%` になります。また、{{cssxref("color")}} は {{cssxref("border-color")}} と同じ色になります。

{{EmbedLiveSample("Custom", "100%", 300)}}

## 形式文法

{{csssyntax}}

## 仕様書

{{Specifications}}

## 関連情報

- {{cssxref("random()")}}
- {{cssxref("random-item()")}}
- [CSS の値と単位](/ja/docs/Web/CSS/Guides/Values_and_units)モジュール
- {{jsxref("Math.random()")}}

---
title: "`<alpha-value>` データ型"
short-title: <alpha-value>
slug: Web/CSS/Reference/Values/alpha-value
l10n:
  sourceCommit: bb5ced11c285b1039e5ee64484ca5609e45a2e93
---

**`<alpha-value>`** は [CSS](/ja/docs/Web/CSS) の[データ型](/ja/docs/Web/CSS/Reference/Values/Data_types)であり、 {{cssxref("&lt;number&gt;")}} または {{cssxref("&lt;percentage&gt;")}} によって色の **{{Glossary("alpha", "アルファチャネル")}}** または**透過性**を表します。

## 関連関数

このデータ型は、次の CSS 関数の引数として使用できます。

- {{cssxref("alpha()")}}
- {{cssxref("color()")}}
- {{cssxref("device-cmyk()")}}
- {{cssxref("hsl()")}}
- {{cssxref("hsl()", "hsla()")}}
- {{cssxref("hwb()")}}
- {{cssxref("lab()")}}
- {{cssxref("lch()")}}
- {{cssxref("oklab()")}}
- {{cssxref("oklch()")}}
- {{cssxref("rgb()")}}
- {{cssxref("rgb()", "rgba()")}}

## 構文

```css
/* <number> 値 */
0
0.125
0.5
1

/* <percentage> 値 */
0%
12.5%
50%
100%
```

### 値

このデータ型は、次のいずれかの値で指定します。

- {{cssxref("number")}}
  - : `0` 以上 `1` 以下の正の値
- {{cssxref("percentage")}}
  - : `0%` 以上 `100%` 以下の `<percentage>`

範囲外の値は有効ですが、範囲内の最も近い限界値に制限されます。

## 解説

`<alpha-value>` の値は {{cssxref("number")}} または {{cssxref("percentage")}} のどちらかで指定します。

数値で指定した場合、有用な範囲は `0` （完全に透明）から `1.0` （完全に不透明）であり、その中間の 10 進数の値です。例えば、`0.5` は前景色が半分、背景色が半分使用されることを示します。`0` から `1` までの範囲外の値も許容されますが、`0` から `1` の範囲に制限されます。

アルファ値がパーセント値で指定された場合、`0%` が完全に透明、`100%` が完全に不透明に対応します。

### 補間

アニメーションの際、CSS の `<alpha-value>` データ型の値は実数の浮動小数点値として{{Glossary("interpolation", "補間")}}されます。補間の速度はアニメーションに関連付けられた[イージング関数](/ja/docs/Web/CSS/Reference/Values/easing-function)によって決まります。

## 形式文法

{{csssyntax}}

## 例

### テキスト色の透明度の設定

次の例では、{{cssxref("rgb()")}} 関数内でアルファ値を引数として指定することで、不透明度 `60%` の色を適用する方法を示しています。`rgb()` 関数は、アルファ値を指定する第四引数をオプションで受け付けます。

```css
/* <rgb()> */
color: rgb(34 12 64 / 60%);
```

## 仕様書

{{Specifications}}

## 関連情報

- [基本的なテキストとフォントの装飾](/ja/docs/Learn_web_development/Core/Text_styling/Fundamentals)
- [CSS データ型](/ja/docs/Web/CSS/Reference/Values/Data_types)
- [CSS 色](/ja/docs/Web/CSS/Guides/Colors)
- {{cssxref("&lt;color&gt;")}}

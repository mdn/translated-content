---
title: "CSSNumericValue: to() メソッド"
short-title: to()
slug: Web/API/CSSNumericValue/to
l10n:
  sourceCommit: 3e9a4ed4d90d0b1793999940290293df7feebba2
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`to()`** は {{domxref("CSSNumericValue")}} インターフェイスのメソッドで、指定された単位の {{domxref("CSSUnitValue")}} に `CSSNumericValue` を変換します。

## 構文

```js-nolint
to(unit)
```

### 引数

- `unit`
  - : `"px"`、`"deg"`、`"s"` のように、変換先の単位名を指定する文字列です。
    単位のない数値には `"number"`、パーセントには `"percent"` を使用します。

### 返値

単位が `unit` である新しい {{domxref("CSSUnitValue")}} です。

### 例外

- `SyntaxError` {{domxref("DOMException")}}
  - : `unit` が有効な CSS 単位でない場合に発生します。
- {{jsxref("TypeError")}}
  - : 次の場合に発生します。
    - `CSSNumericValue` が項を単一の値に結合できない計算式である場合。
      例えば、`em` の大きさはフォントの大きさに依存するため、`calc(1px + 1em)` は結合できません。
      長さに長さを乗算した `calc(1px * 2px)` のような値も、単一の単位で表せないため結合できません。
    - 値を `unit` に変換できない場合。
      例えば、`px` を `s` に、または `px` を `em` に変換することはできません。

## 解説

このメソッドは、互いに固定の関係を持つ単位間のみ変換できます。
対象となる単位は次のとおりです。

- 絶対的な長さ: `px`、`cm`、`mm`、`Q`、`in`、`pt`、`pc`
- 角度: `deg`、`rad`、`grad`、`turn`
- 時間: `s`、`ms`
- 周波数: `Hz`、`kHz`
- 解像度: `dpi`、`dpcm`、`dppx`

`em`、`vw`、`%` などの相対単位の大きさは、フォントの大きさや要素の包含ブロックのサイズなど、ページの状態に依存するため、他の単位に変換できません。

`CSSNumericValue` が計算式である場合、このメソッドは最初にその項を結合します。
すべての項を単一の単位に変換できれば、結合できます。例えば、`calc(100px + 1in)` は `196px` に、`max(1px, 1in)` は `96px` に変換できます。
`1px` と `1em` などの項を結合できない場合、または結合すると長さ同士を乗算した単位になる場合は失敗します。

## 例

### 値を別の単位に変換

```js
console.log(CSS.in(1).to("px").toString()); // "96px"
console.log(CSS.turn(1).to("deg").toString()); // "360deg"
console.log(CSS.ms(500).to("s").toString()); // "0.5s"
```

### 計算式を変換

計算式のすべての項を同じ単位に変換できる場合、`to()` はそれらを単一の値に結合します。

```js
const sum = CSS.px(100).add(CSS.in(1));
console.log(sum.toString()); // "calc(100px + 1in)"
console.log(sum.to("px").toString()); // "196px"
```

### 変換できない値

相対的な長さを含む和を変換する場合、または長さを時間に変換する場合、`TypeError` が発生します。

```js
try {
  CSS.px(1).add(CSS.em(1)).to("px");
} catch (e) {
  console.log(e instanceof TypeError); // true
}

try {
  CSS.px(10).to("s");
} catch (e) {
  console.log(e instanceof TypeError); // true
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("CSSNumericValue.toSum()")}}
- {{domxref("CSSUnitValue")}}
- [CSS の値と単位](/ja/docs/Web/CSS/Guides/Values_and_units)
- [CSS 型付きオブジェクトモデルの使用](/ja/docs/Web/API/CSS_Typed_OM_API/Guide)

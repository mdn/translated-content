---
title: "CSSNumericValue: type() メソッド"
short-title: type()
slug: Web/API/CSSNumericValue/type
l10n:
  sourceCommit: 3e9a4ed4d90d0b1793999940290293df7feebba2
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`type()`** は {{domxref("CSSNumericValue")}} インターフェイスのメソッドで、長さ、角度、時間など、`CSSNumericValue` の型を記述する `CSSNumericType` 辞書を返します。

## 構文

```js-nolint
type()
```

### 引数

なし。

### 返値

次のプロパティを持つ `CSSNumericType` 辞書（オブジェクト）です。
値に適用されるプロパティのみが含まれるため、単位のない数値の型は `{}` になります。

- `length`、`angle`、`time`、`frequency`、`resolution`、`flex`、`percent`
  - : 値に含まれるそれぞれの基本型の累乗を表す整数です。`0` でない場合のみ含まれます。
    例えば、長さの型は `{ length: 1 }`、長さに長さを乗算した型は `{ length: 2 }` です。
- `percentHint`
  - : 値に含まれるパーセントが、レイアウト時にどの基本型になるかを示す `"length"` のような文字列です。
    パーセントと別の型が混在する場合のみ含まれます。

### 例外

なし。

## 解説

すべての数値には型があります。型は、長さ（`px` や `em` など）、角度（`deg` など）、時間（`s` や `ms`）、周波数（`Hz` や `kHz`）、解像度（`dpi` など）、フレックス (`fr`)、パーセント (`%`) という一つ以上の基本型で構成されます。
ほとんどの値は累乗が `1` の単一の基本型を持ちます。

計算式にすると型が変わります。
値を乗算すると基本型の累乗が加算されるため、`10px * 2px` は面積である `{ length: 2 }` になります。
除算すると累乗が減算されるため、`100px / 2s` は速度である `{ length: 1, time: -1 }`、`10px / 2px` は単位のない数値である `{}` になります。

`calc(50% + 10px)` のようにパーセントと別の型を加算すると、ページのレイアウト時に幅の 50% は長さになるため、そのパーセントは長さになります。
したがって、この型はパーセントを含む長さである `{ length: 1, percentHint: "length" }` と報告されます。

## 例

### 単一の値の型を取得

```js
console.log(CSS.px(10).type()); // { length: 1 }
console.log(CSS.deg(45).type()); // { angle: 1 }
console.log(CSS.number(3).type()); // {}
```

### 計算式の型を取得

```js
console.log(CSS.px(2).mul(CSS.px(3)).type()); // { length: 2 }
console.log(CSS.px(100).div(CSS.s(2)).type()); // { length: 1, time: -1 }
console.log(CSS.px(10).div(CSS.px(2)).type()); // {}
```

### パーセントを含む値の型を取得

```js
const width = CSS.percent(50).add(CSS.px(10));
console.log(width.type()); // { length: 1, percentHint: "length" }
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("CSSNumericValue.add()")}}
- {{domxref("CSSNumericValue.mul()")}}
- [CSS の値と単位](/ja/docs/Web/CSS/Guides/Values_and_units)
- [CSS 型付きオブジェクトモデルの使用](/ja/docs/Web/API/CSS_Typed_OM_API/Guide)

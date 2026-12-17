---
title: Number.MAX_SAFE_INTEGER
short-title: MAX_SAFE_INTEGER
slug: Web/JavaScript/Reference/Global_Objects/Number/MAX_SAFE_INTEGER
l10n:
  sourceCommit: 9de14917b151f7db567a65d44c2685cea754b12a
---

**`Number.MAX_SAFE_INTEGER`** は静的データプロパティで、JavaScript における安全な整数の最大値 (2<sup>53</sup> – 1) を表します。

もっと大きな整数には、 {{jsxref("BigInt")}} を使用することを検討してください。

{{InteractiveExample("JavaScript デモ: Number.MAX_SAFE_INTEGER")}}

```js interactive-example
const x = Number.MAX_SAFE_INTEGER + 1;
const y = Number.MAX_SAFE_INTEGER + 2;

console.log(Number.MAX_SAFE_INTEGER);
// 予想される結果: 9007199254740991

console.log(x);
// 予想される結果: 9007199254740992

console.log(x === y);
// 予想される結果: true
```

## 値

`9007199254740991` （9,007,199,254,740,991、または \~9 千兆）。

{{js_property_attributes(0, 0, 0)}}

## 解説

[倍精度浮動小数点型数値](https://ja.wikipedia.org/wiki/%E5%80%8D%E7%B2%BE%E5%BA%A6%E6%B5%AE%E5%8B%95%E5%B0%8F%E6%95%B0%E7%82%B9%E6%95%B0)は[仮数部](/ja/docs/Web/JavaScript/Reference/Global_Objects/Number#数値エンコーディング)を表わすのに 52 ビットしかないため、安全に表現できる整数は -(2<sup>53</sup> – 1) と 2<sup>53</sup> – 1 との間です。この文脈で示している「安全」とは、整数を正確に表現し、正しく比較する能力を指します。たとえば、 `Number.MAX_SAFE_INTEGER + 1 === Number.MAX_SAFE_INTEGER + 2` は、数学的には不正確ですが true と評価されます。詳細については {{jsxref("Number.isSafeInteger()")}} を見てください。

{{jsxref("Number.EPSILON")}} でも述べたように、数値の精度は桁数に依存します。`Number.MAX_SAFE_INTEGER` は整数レベルの演算を正確に実行できる最大の値ですが、それより大きな数値でも、有意な演算を整数レベルの精度なしに実行することはできます。JavaScript で表現できる最大の数値は実際には {{jsxref("Number.MAX_VALUE")}} で、およそ 1.7976931348623157 × 10<sup>308</sup>です。

`MAX_SAFE_INTEGER` は {{jsxref("Number")}} の静的なプロパティなので、数値のプロパティとしてではなく、常に `Number.MAX_SAFE_INTEGER` として使うようにしてください。

## 例

### MAX_SAFE_INTEGER の返値

```js
Number.MAX_SAFE_INTEGER; // 9007199254740991
```

### MAX_SAFE_INTEGER と EPSILON の関係

{{jsxref("Number.EPSILON")}} は 2<sup>-52</sup> であり、 `MAX_SAFE_INTEGER` は 2<sup>53</sup> - 1 です。どちらも仮数部の幅である 53 ビット（最上位ビットは常に 1）から来ています。これらを乗算すると、2 にとても近い（しかし等しくはない）値が得られます。

```js
Number.MAX_SAFE_INTEGER * Number.EPSILON; // 1.9999999999999998
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`Number.MAX_SAFE_INTEGER` のポリフィル (`core-js`)](https://core-js.io/docs/features/ecmascript/number)
- [es-shims による `Number.MAX_SAFE_INTEGER` のポリフィル](https://www.npmjs.com/package/es-constants)
- {{jsxref("Number.MIN_SAFE_INTEGER")}}
- {{jsxref("Number.MAX_VALUE")}}
- {{jsxref("Number.isSafeInteger()")}}
- {{jsxref("BigInt")}}

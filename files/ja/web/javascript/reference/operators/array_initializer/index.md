---
title: 配列初期化子（配列リテラル）
slug: Web/JavaScript/Reference/Operators/Array_initializer
l10n:
  sourceCommit: 52efe757952fde32b197b8ae9395f8f2a3bc7a9f
---

**配列初期化子**は、**配列リテラル**とも呼ばれ、配列の要素として評価される式を 0 個以上、カンマで区切り、大括弧 (`[]`) で囲んだものです。配列は {{jsxref("Array/Array", "Array()")}} コンストラクターを使用して初期化することもできます。

{{InteractiveExample("JavaScript デモ: 配列初期化子")}}

```js interactive-example
const array1 = ["foo", 42];
console.log(array1[1]);
// 予想される結果: 42

const array2 = [...array1, "something else"];
console.log(array2[2]);
// 予想される結果: "something else"
```

## 構文

```js-nolint
[
  "foo",
  42,
  {},
  [],
  () => {},
  /* 空スロット */,
  ...spreadElement,
]
```

## 解説

配列初期化子は、{{jsxref("Array")}} の初期化を記述する式です。JavaScript の配列には、任意の型や混在した型の要素を格納できます。

[末尾のカンマ](/ja/docs/Web/JavaScript/Reference/Trailing_commas)は使用できます。しかし、末尾のカンマ以外の、2 つの式に囲まれていないカンマを置くと、空スロットを作成するので、配列が[疎配列](/ja/docs/Web/JavaScript/Guide/Indexed_collections#疎配列)になります。

## 例

### 配列の作成

要素を持たない空の配列は、次のように作成できます。

```js
const array = [];
```

カンマで区切って要素を追加できます。さらなるオブジェクト、配列、その他の式を内包することもできます。

```js
const array = [
  365 * 24 * 60,
  "minutes",
  365 * 24 * 60 - 600,
  { moments: "so dear" },
];
```

### スプレッド要素

配列リテラルは[スプレッド構文](/ja/docs/Web/JavaScript/Reference/Operators/Spread_syntax)に対応しています。この構文は式を反復処理し、生成されたそれぞれの要素を新しい配列に追加しますが、要素自体はコピーしません。これを使用して、別のコレクションの[浅いコピー](/ja/docs/Glossary/Shallow_copy)を作成したり、{{jsxref("Map")}} や {{jsxref("Set")}} のような配列以外の反復可能オブジェクトから配列を作成したりできます。

```js
const array1 = [3, 1, 4];
const array2 = [1, 5, 9];

const clonedArray1 = [...array1];
// [3, 1, 4]

const mergedArray = [...array1, ...array2];
// [3, 1, 4, 1, 5, 9]

const unique = [...new Set(mergedArray)];
// [3, 1, 4, 5, 9]
```

### 疎配列

> [!WARNING]
> 疎配列はパフォーマンスが低下し、[一貫性のない挙動](/ja/docs/Web/JavaScript/Reference/Global_Objects/Array#配列メソッドと空のスロット)をします。ほとんどの場合、意図しないものです。空スロットを持つ配列を作成する必要がある場合は、コメントを追加してください。

```js-nolint
const sparse1 = [/* 空スロット */, 1];
const sparse2 = [0, /* 空スロット */, 2];
const sparse3 = [0, 1, /* 空スロット */];

console.log(sparse1.length, sparse2.length, sparse3.length); // 2 3 3
console.log(0 in sparse1); // false
console.log(1 in sparse2); // false
console.log(2 in sparse3); // false
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [インデックス付きコレクション](/ja/docs/Web/JavaScript/Guide/Indexed_collections)
- {{jsxref("Array")}}
- [字句文法](/ja/docs/Web/JavaScript/Reference/Lexical_grammar)

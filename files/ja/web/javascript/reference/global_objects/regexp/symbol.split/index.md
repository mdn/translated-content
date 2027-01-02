---
title: RegExp.prototype[Symbol.split]()
short-title: "[Symbol.split]()"
slug: Web/JavaScript/Reference/Global_Objects/RegExp/Symbol.split
l10n:
  sourceCommit: 9de14917b151f7db567a65d44c2685cea754b12a
---

**`[Symbol.split]()`** は {{jsxref("RegExp")}} インスタンスのメソッドで、 [`String.prototype.split`](/ja/docs/Web/JavaScript/Reference/Global_Objects/String/split) にセパレーターとして正規表現が渡されたときにどのように動作するのかを指定します。

{{InteractiveExample("JavaScript デモ: RegExp.prototype[Symbol.split]()")}}

```js interactive-example
class RegExp1 extends RegExp {
  [Symbol.split](str, limit) {
    const result = RegExp.prototype[Symbol.split].call(this, str, limit);
    return result.map((x) => `(${x})`);
  }
}

console.log("2016-01-02".split(new RegExp1("-")));
// 予想される結果: Array ["(2016)", "(01)", "(02)"]

console.log("2016-01-02".split(/-/));
// 予想される結果: Array ["2016", "01", "02"]
```

## 構文

```js-nolint
regexp[Symbol.split](str)
regexp[Symbol.split](str, limit)
```

### 引数

- `str`
  - : 分割操作の対象。
- `limit` {{optional_inline}}
  - : 検出される分割数の制限を指定する整数。 `[Symbol.split]()` メソッドは、 `this` RegExp パターン (または上記の構文では `regexp`) に一致するたびに、分割項目の数が `limit` と一致するか、文字列が `this` パターンを満たなくなるまで、分割を行います。

### 返値

要素として部分文字列を含む配列 ({{jsxref("Array")}})。

## 解説

このメソッドは、`RegExp` サブクラス内で `split()` の動作をカスタマイズするために存在します。`RegExp` がセパレーターとして渡された場合、{{jsxref("String.prototype.split()")}} で内部的に呼び出されます。たとえば、次の 2 つの例は同じ結果を返します。

```js
"a-b-c".split(/-/);

/-/[Symbol.split]("a-b-c");
```

[`[Symbol.matchAll]()`](/ja/docs/Web/JavaScript/Reference/Global_Objects/RegExp/Symbol.matchAll) と同様、`[Symbol.split]()` は [`[Symbol.species]`](/ja/docs/Web/JavaScript/Reference/Global_Objects/RegExp/Symbol.species) を使用して新しい正規表現を作成するところから始め、元の正規表現が変更されないようにします。コンストラクターには `this` と元のフラグ、および元のフラグに `y` フラグが含まれていない場合は `y` フラグが渡されます。`g` フラグはこのメソッドの動作とは無関係です。デフォルトでは、`RegExp()` コンストラクターの動作により、[`lastIndex`](/ja/docs/Web/JavaScript/Reference/Global_Objects/RegExp/lastIndex) は 0 から始まります。

対象の文字列が空で、正規表現が空文字列に一致できる場合（例えば `/a?/`）、空の配列が返されます。そうでない場合、正規表現が空文字列に一致できなければ `[""]` が返されます。

正規表現の [`exec()`](/ja/docs/Web/JavaScript/Reference/Global_Objects/RegExp/exec) メソッドは繰り返し呼び出され、文字列の末尾に到達するまで、その都度 `lastIndex` が進みます。現在の一致が空文字列である場合、または正規表現が現在の位置で一致しない場合（粘着的なので）、`lastIndex` は進みます。正規表現が[Unicode 対応](/ja/docs/Web/JavaScript/Reference/Global_Objects/RegExp/unicode#unicode_対応モード)であれば、Unicode コードポイント 1 つ分進みます。そうでなければ、UTF-16 コード単位 1 つ分進みます。

```js
console.log("😄".split(/(?:)/g)); // [ '\ud83d', '\ude04' ]
console.log("😄".split(/(?:)/gu)); // [ '😄' ]
```

一致ごとに、直前に一致した文字列の末尾と現在一致した文字列の先頭の間にある部分文字列が、まず結果配列に追加されます。その後、キャプチャグループの値が 1 つずつ追加されます。返される配列の長さは、指定された場合は `limit` 引数を超えません。配列が埋まっている場合、最後の一致とそのキャプチャグループがすべて返されるとは限りません。

文字列中に一致する箇所が 1 つもなかった場合、対象の文字列を配列で囲んで、そのまま返します。

## 例

### 直接呼出し

`this` の扱いと引数の並び順を除いて、このメソッドは {{jsxref("String.prototype.split()")}} とほとんど同じように使用できます。

```js
const re = /-/g;
const str = "2016-01-02";
const result = re[Symbol.split](str);
console.log(result); // ["2016", "01", "02"]
```

### サブクラスで `[Symbol.split]()` を使用する

デフォルトの動作を修正するために、{{jsxref("RegExp")}} のサブクラスで `[Symbol.split]()` メソッドをオーバーライドできます。

```js
class MyRegExp extends RegExp {
  [Symbol.split](str, limit) {
    const result = RegExp.prototype[Symbol.split].call(this, str, limit);
    return result.map((x) => `(${x})`);
  }
}

const re = new MyRegExp("-");
const str = "2016-01-02";
const result = str.split(re); // String.prototype.split は re[Symbol.split]() を呼び出す
console.log(result); // ["(2016)", "(01)", "(02)"]
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`RegExp.prototype[Symbol.split]` のポリフィル (`core-js`)](https://core-js.io/docs/features/ecmascript/string-regexp)
- {{jsxref("String.prototype.split()")}}
- [`RegExp.prototype[Symbol.match]()`](/ja/docs/Web/JavaScript/Reference/Global_Objects/RegExp/Symbol.match)
- [`RegExp.prototype[Symbol.matchAll]()`](/ja/docs/Web/JavaScript/Reference/Global_Objects/RegExp/Symbol.matchAll)
- [`RegExp.prototype[Symbol.replace]()`](/ja/docs/Web/JavaScript/Reference/Global_Objects/RegExp/Symbol.replace)
- [`RegExp.prototype[Symbol.search]()`](/ja/docs/Web/JavaScript/Reference/Global_Objects/RegExp/Symbol.search)
- {{jsxref("RegExp.prototype.exec()")}}
- {{jsxref("RegExp.prototype.test()")}}
- {{jsxref("Symbol.split")}}

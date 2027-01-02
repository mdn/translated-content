---
title: Reflect.preventExtensions()
short-title: preventExtensions()
slug: Web/JavaScript/Reference/Global_Objects/Reflect/preventExtensions
l10n:
  sourceCommit: 9de14917b151f7db567a65d44c2685cea754b12a
---

**`Reflect.preventExtensions()`** は静的メソッドで、{{jsxref("Object.preventExtensions()")}} に似ています。オブジェクトに新しいプロパティが追加されることを防止します（つまり、オブジェクトの将来の拡張を防止します）。

{{InteractiveExample("JavaScript デモ: Reflect.preventExtensions()")}}

```js interactive-example
const object = {};

console.log(Reflect.isExtensible(object));
// 予想される結果: true

Reflect.preventExtensions(object);

console.log(Reflect.isExtensible(object));
// 予想される結果: false
```

## 構文

```js-nolint
Reflect.preventExtensions(target)
```

### 引数

- `target`
  - : 拡張を防止する対象のオブジェクトです。

### 返値

対象が拡張の防止を設定できたかどうかを示す論理値 ({{jsxref("Boolean")}}) です。

### 例外

- {{jsxref("TypeError")}}
  - : `target` がオブジェクトではない場合に発生します。

## 解説

`Reflect.preventExtensions()` は、オブジェクトの拡張を防止するリフレクション機能を提供します。`Object.preventExtensions()` との相違点は以下の通りです。

- `Reflect.preventExtensions()` は、対象がオブジェクトでない場合に {{jsxref("TypeError")}} を発生させます。一方、`Object.preventExtensions()` は、オブジェクトでない対象を常にそのまま返します。
- `Reflect.preventExtensions()` は、対象に拡張の防止を設定できたかどうかを示す論理値 ({{jsxref("Boolean")}}) を返します。一方、`Object.preventExtensions()` は対象のオブジェクトを返します。

`Reflect.preventExtensions()` は、`target` の `[[PreventExtensions]]` [オブジェクト内部メソッド](/ja/docs/Web/JavaScript/Reference/Global_Objects/Proxy#object_internal_methods) を呼び出します。

## 例

### Reflect.preventExtensions() の使用

{{jsxref("Object.preventExtensions()")}} も参照してください。

```js
// オブジェクトは既定で拡張可能。
const empty = {};
Reflect.isExtensible(empty); // true

// ...しかし、変更できる。
Reflect.preventExtensions(empty);
Reflect.isExtensible(empty); // false
```

### Object.preventExtensions() との違い

このメソッドへの最初の引数がオブジェクトでない（プリミティブ）場合、{{jsxref("TypeError")}} が発生します。{{jsxref("Object.preventExtensions()")}} の場合、オブジェクトでない `target` はエラーなくそのまま返されます。

```js
Reflect.preventExtensions(1);
// TypeError: 1 is not an object

Object.preventExtensions(1);
// 1
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`Reflect.preventExtensions` のポリフィル (`core-js`)](https://core-js.io/docs/features/ecmascript/reflect)
- {{jsxref("Reflect")}}
- {{jsxref("Object.preventExtensions()")}}
- [`handler.preventExtensions()`](/ja/docs/Web/JavaScript/Reference/Global_Objects/Proxy/Proxy/preventExtensions)

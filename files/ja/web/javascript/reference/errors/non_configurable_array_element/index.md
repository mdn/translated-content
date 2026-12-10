---
title: "TypeError: can't delete non-configurable array element"
slug: Web/JavaScript/Reference/Errors/Non_configurable_array_element
l10n:
  sourceCommit: 52efe757952fde32b197b8ae9395f8f2a3bc7a9f
---

JavaScript の例外 "can't delete non-configurable array element" は、配列を[短縮](/ja/docs/Web/JavaScript/Reference/Global_Objects/Array/length#配列の短縮)しようとしたときに配列の要素の 1 つが[構成不可](/ja/docs/Web/JavaScript/Guide/Data_structures#プロパティ)であった場合に発生します。

## エラーメッセージ

```plain
TypeError: Cannot delete property '1' of [object Array] (V8-based)
TypeError: can't delete non-configurable array element (Firefox)
TypeError: Unable to delete property. (Safari)
```

## エラー型

{{jsxref("TypeError")}}

## エラーの原因

配列を[短縮](/ja/docs/Web/JavaScript/Reference/Global_Objects/Array/length#配列の短縮)しようとしていますが、配列の要素が[構成不可](/ja/docs/Web/JavaScript/Guide/Data_structures#プロパティ)です。
配列の短縮をするとき、新しい配列の長さを超える要素は削除されますが、この状況では失敗します。

`configurable` 属性はプロパティをオブジェクトから削除できるかどうか、および (`writable` 以外の) 変更できるかどうかを制御します。

通常、[配列初期化子](/ja/docs/Web/JavaScript/Reference/Operators/Array_initializer)で生成されたオブジェクトのプロパティは構成可能です。しかし、たとえば {{jsxref("Object.defineProperty()")}} が使用された場合、既定ではプロパティは構成不可になります。

## 例

### `Object.defineProperty` で生成した構成不可のプロパティ

{{jsxref("Object.defineProperty()")}} は、構成可能であることを指定しなかった場合、デフォルトで構成不可のプロパティを生成します。

```js example-bad
"use strict";
const arr = [];
Object.defineProperty(arr, 0, { value: 0 });
Object.defineProperty(arr, 1, { value: "1" });

arr.length = 1;
// TypeError: can't delete non-configurable array element
```

配列を短縮したい場合、要素を構成可能に構成する必要があります。

```js example-good
"use strict";
const arr = [];
Object.defineProperty(arr, 0, { value: 0, configurable: true });
Object.defineProperty(arr, 1, { value: "1", configurable: true });

arr.length = 1;
```

### 封印された配列

{{jsxref("Object.seal()")}} 関数はすべての存在する要素を構成不可にします。

```js example-bad
"use strict";
const arr = [1, 2, 3];
Object.seal(arr);

arr.length = 1;
// TypeError: can't delete non-configurable array element
```

{{jsxref("Object.seal()")}} の呼び出しを削除するか、配列のコピーを取る必要があります。
コピーの場合、コピーした配列の短縮は元の配列の長さに影響しません。

```js example-good
"use strict";
const arr = [1, 2, 3];
Object.seal(arr);

// 配列のコピーを作成して短縮
const copy = Array.from(arr);
copy.length = 1;
// arr.length === 3
```

## 関連情報

- [\[\[Configurable\]\]](/ja/docs/Web/JavaScript/Guide/Data_structures#プロパティ)
- {{jsxref("Array/length", "length")}}
- {{jsxref("Object.defineProperty()")}}
- {{jsxref("Object.seal()")}}

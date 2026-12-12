---
title: DisposableStack.prototype.defer()
short-title: defer()
slug: Web/JavaScript/Reference/Global_Objects/DisposableStack/defer
l10n:
  sourceCommit: 11449f5f9b7c64af49c2a1c54e3332e473ace92b
---

{{jsxref("DisposableStack")}} インスタンスの **`defer()`** メソッドは、スタックが破棄されるときに呼び出されるコールバック関数を受け取ります。

## 構文

```js-nolint
defer(onDispose)
```

### 引数

- `onDispose`
  - : スタックが破棄されるときに呼び出される関数です。この関数は引数を受け取りません。

### 返値

なし ({{jsxref("undefined")}}).

### 例外

- {{jsxref("TypeError")}}
  - : `onDispose` が関数でない場合にスローされます。
- {{jsxref("ReferenceError")}}
  - : スタックがすでに破棄されている場合にスローされます。

## 解説

`defer()` の主な目的は、特定のリソースの破棄に固有ではないクリーンアップコールバックを登録することです。コールバックがリソースに固有の場合は、代わりに {{jsxref("DisposableStack/use", "use()")}} または {{jsxref("DisposableStack/adopt", "adopt()")}} を使用してください。また、自分のコード内でリソースを所有していない場合にも `defer` を使用できます。

```js
function consumeReader(reader) {
  using disposer = new DisposableStack();
  disposer.defer(() => reader.releaseLock());
  // reader に対する何らかの処理
}
```

## 例

### defer() の使用

この関数は、複数の非同期操作が同時に実行されないようにする単純なロックを設定します。関数が完了すると、ロックが解除されます。

```js
let isLocked = false;

async function requestWithLock(url, options) {
  if (isLocked) {
    return undefined;
  }
  using disposer = new DisposableStack();
  isLocked = true;
  disposer.defer(() => (isLocked = false));
  const data = await fetch(url, options).then((res) => res.json());
  return data;
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`DisposableStack.prototype.defer` のポリフィル (`core-js`)](https://core-js.io/docs/features/ecmascript/explicit-resource-management)
- [JavaScript のリソース管理](/ja/docs/Web/JavaScript/Guide/Resource_management)
- {{jsxref("DisposableStack")}}
- {{jsxref("DisposableStack.prototype.adopt()")}}
- {{jsxref("DisposableStack.prototype.use()")}}

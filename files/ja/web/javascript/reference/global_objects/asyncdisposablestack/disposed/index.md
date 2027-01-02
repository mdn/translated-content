---
title: AsyncDisposableStack.prototype.disposed
short-title: disposed
slug: Web/JavaScript/Reference/Global_Objects/AsyncDisposableStack/disposed
l10n:
  sourceCommit: 9de14917b151f7db567a65d44c2685cea754b12a
---

**`disposed`** は {{jsxref("AsyncDisposableStack")}} インスタンスのアクセサープロパティで、以下のいずれかの操作によってこの `AsyncDisposableStack` が破棄または移動されたかどうかを示す論理値を返します。

- {{jsxref("AsyncDisposableStack/disposeAsync", "disposeAsync()")}} メソッドを呼び出した場合
- {{jsxref("AsyncDisposableStack/move", "move()")}} メソッドを呼び出した場合
- {{jsxref("Statements/await_using", "await using")}} を使って宣言され、変数がスコープ外に出た場合（このとき、[`[Symbol.asyncDispose]()`](/ja/docs/Web/JavaScript/Reference/Global_Objects/AsyncDisposableStack/Symbol.asyncDispose) メソッドが自動的に呼び出されます）

## 例

### スタックが破棄されているかどうかの確認

```js
const disposer = new AsyncDisposableStack();
console.log(disposer.disposed); // false
await disposer.disposeAsync();
console.log(disposer.disposed); // true
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`AsyncDisposableStack.prototype.disposed` のポリフィル (`core-js`)](https://core-js.io/docs/features/ecmascript/explicit-resource-management)
- [JavaScript のリソース管理](/ja/docs/Web/JavaScript/Guide/Resource_management)

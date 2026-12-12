---
title: DisposableStack.prototype.disposed
short-title: disposed
slug: Web/JavaScript/Reference/Global_Objects/DisposableStack/disposed
l10n:
  sourceCommit: 11449f5f9b7c64af49c2a1c54e3332e473ace92b
---

**`disposed`** は {{jsxref("DisposableStack")}} インスタンスのアクセサープロパティで、次のいずれかの操作によってこの `DisposableStack` が破棄または移動されたかどうかを示す論理値を返します。

- {{jsxref("DisposableStack/dispose", "dispose()")}} メソッドを呼び出す
- {{jsxref("DisposableStack/move", "move()")}} メソッドを呼び出す
- 変数を {{jsxref("Statements/using", "using")}} を使って宣言し、スコープ外に出る（このとき [`[Symbol.dispose]()`](/ja/docs/Web/JavaScript/Reference/Global_Objects/DisposableStack/Symbol.dispose) メソッドが自動的に呼び出されます）

## 例

### スタックが破棄されているか確認する

```js
const disposer = new DisposableStack();
console.log(disposer.disposed); // false
disposer.dispose();
console.log(disposer.disposed); // true
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`DisposableStack.prototype.disposed` のポリフィル (`core-js`)](https://core-js.io/docs/features/ecmascript/explicit-resource-management)
- [JavaScript のリソース管理](/ja/docs/Web/JavaScript/Guide/Resource_management)

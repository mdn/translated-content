---
title: DisposableStack.prototype[Symbol.dispose]()
short-title: "[Symbol.dispose]()"
slug: Web/JavaScript/Reference/Global_Objects/DisposableStack/Symbol.dispose
l10n:
  sourceCommit: 11449f5f9b7c64af49c2a1c54e3332e473ace92b
---

**`[Symbol.dispose]()`** は {{jsxref("DisposableStack")}} インスタンスのメソッドで、「破棄可能プロトコル」を実装しており、{{jsxref("Statements/using", "using")}} または {{jsxref("Statements/await_using", "await using")}} とともに使用したときにオブジェクトを破棄できるようにします。これは、{{jsxref("DisposableStack/dispose", "dispose()")}} メソッドの別名です。

## 構文

```js-nolint
disposableStack[Symbol.dispose]()
```

### 引数

なし。

### 返値

なし ({{jsxref("undefined")}}).

## 例

### `using` によるスタックの宣言

`Symbol.dispose` メソッドは、`using` 宣言内で自動的に呼び出されることを意図しています。

```js
{
  using disposer = new DisposableStack();
  const resource = disposer.use(new Resource());
  resource.doSomething();
  // 関数の終了直前にスタックが破棄され、
  // リソースも破棄される
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`DisposableStack.prototype[Symbol.dispose]` のポリフィル (`core-js`)](https://core-js.io/docs/features/ecmascript/explicit-resource-management)
- [JavaScript のリソース管理](/ja/docs/Web/JavaScript/Guide/Resource_management)
- {{jsxref("DisposableStack")}}
- {{jsxref("DisposableStack.prototype.dispose()")}}

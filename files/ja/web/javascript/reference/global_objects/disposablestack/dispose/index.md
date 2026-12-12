---
title: DisposableStack.prototype.dispose()
short-title: dispose()
slug: Web/JavaScript/Reference/Global_Objects/DisposableStack/dispose
l10n:
  sourceCommit: 11449f5f9b7c64af49c2a1c54e3332e473ace92b
---

**`dispose()`** は {{jsxref("DisposableStack")}} インスタンスのメソッドで、登録されているすべてのディスポーザーを登録順とは逆の順序で呼び出すことで、このスタックを破棄します。スタックがすでに破棄されている場合、このメソッドは何も行いません。

これは、スコープ終了時に `using disposer = new DisposableStack()` と同じ処理を実行します。スコープ終了時以外の場所でクリーンアップが必要な場合に使用できます。

## 構文

```js-nolint
dispose()
```

### 引数

なし。

### 返値

なし ({{jsxref("undefined")}}).

### 例外

- {{jsxref("SuppressedError")}}
  - : スタック内の複数のディスポーザーでエラーが発生した場合に発生します。エラーが 1 つだけの場合は、その元のエラーがそのまま再度発生します。それ以外の場合、追加のエラーごとに新しい {{jsxref("SuppressedError")}} が作成され、元のエラーは `suppressed` プロパティに、新しいエラーは `error` プロパティに設定されます。

## 例

### スタックの破棄

ここでは、{{jsxref("DisposableStack/use", "use()")}}、{{jsxref("DisposableStack/adopt", "adopt()")}}、{{jsxref("DisposableStack/defer", "defer()")}} メソッドを使用して、スタックに 3 つのディスポーザーを追加します。`dispose()` を呼び出すと、ディスポーザーは登録順とは逆の順序で呼び出されます。

通常、`dispose()` を手動で呼び出す必要はありません。スタックを {{jsxref("Statements/using", "using")}} で宣言すると、スコープを抜けるときに [`[Symbol.dispose]()`](/ja/docs/Web/JavaScript/Reference/Global_Objects/DisposableStack/Symbol.dispose) メソッドが自動的に呼び出されます。

```js
class Resource {
  dispose() {
    console.log("Resource disposed");
  }
  [Symbol.dispose]() {
    console.log("Resource disposed via Symbol.dispose");
  }
}

{
  const disposer = new DisposableStack();
  const resource = disposer.use(new Resource());
  const resource2 = disposer.adopt(new Resource(), (resource) =>
    resource.dispose(),
  );
  disposer.defer(() => console.log("Deferred disposer"));
  disposer.dispose();
  // 次の順序でログ出力:
  // Deferred disposer
  // Resource disposed
  // Resource disposed via Symbol.dispose
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`DisposableStack.prototype.dispose` のポリフィル (`core-js`)](https://core-js.io/docs/features/ecmascript/explicit-resource-management)
- [JavaScript のリソース管理](/ja/docs/Web/JavaScript/Guide/Resource_management)
- {{jsxref("DisposableStack")}}
- {{jsxref("DisposableStack.prototype.adopt()")}}
- {{jsxref("DisposableStack.prototype.defer()")}}
- {{jsxref("DisposableStack.prototype.use()")}}
- [`DisposableStack.prototype[Symbol.dispose]()`](/ja/docs/Web/JavaScript/Reference/Global_Objects/DisposableStack/Symbol.dispose)

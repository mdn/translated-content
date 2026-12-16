---
title: DisposableStack.prototype.adopt()
short-title: adopt()
slug: Web/JavaScript/Reference/Global_Objects/DisposableStack/adopt
l10n:
  sourceCommit: 9de14917b151f7db567a65d44c2685cea754b12a
---

**`adopt()`** は {{jsxref("DisposableStack")}} インスタンスのメソッドで、独自の破棄関数を提供することで、破棄可能プロトコルを実装していない値をスタックに登録します。

## 構文

```js-nolint
adopt(value, onDispose)
```

### 引数

- `value`
  - : スタックに登録する任意の値です。
- `onDispose`
  - : スタックが破棄されるときに呼び出される関数です。この関数は引数として `value` のみを受け取ります。

### 返値

渡された `value` をそのまま返します。

### 例外

- {{jsxref("TypeError")}}
  - : `onDispose` が関数でない場合に発生します。
- {{jsxref("ReferenceError")}}
  - : スタックがすでに破棄されている場合に発生します。

## 解説

`adopt()` の主な目的は、破棄可能プロトコルを実装していない値をスタックに登録することです。値がすでに破棄可能である場合は、代わりに {{jsxref("DisposableStack/use", "use()")}} を使用できます。このメソッドは、値の `[Symbol.dispose]()` メソッドを破棄関数として自動的に使用します。

`adopt(value, onDispose)` は `defer(() => onDispose(value))` とほぼ同じですが、リソースの宣言と登録を同じ行で行うことができます。これにより、リソースの作成と登録の間にエラーが発生してリソースがリークする可能性を最小限に抑えられます。

```js example-good
using disposer = new DisposableStack();
const reader = disposer.adopt(stream.getReader(), (reader) =>
  reader.releaseLock(),
);
```

```js example-bad
using disposer = new DisposableStack();
const reader = stream.getReader();
// この行の間にコードが追加されてエラーが発生すると、
// ストリームは永久にロックされたままになる
disposer.defer(() => reader.close());
```

「リソースは宣言と同時に登録する」という考え方に沿い、リソースを別の文に切り出すのではなく、リソースを取得する式を常に `adopt()` でラップしてください。

```js example-bad
using disposer = new DisposableStack();
const reader = stream.getReader();
disposer.adopt(reader, (reader) => reader.close());
```

## 例

### adopt() の使用

このコードは、{{domxref("ReadableStream")}} を {{domxref("ReadableStreamDefaultReader")}} 経由で使用します。リーダーは破棄可能プロトコルを実装していないため、`adopt()` を使用してスタックに登録します。

```js
{
  using disposer = new DisposableStack();
  const reader = disposer.adopt(stream.getReader(), (reader) =>
    reader.releaseLock(),
  );
  const { value, done } = reader.read();
  if (!done) {
    // 値を処理
  }
  // 終了する前に reader.releaseLock() メソッドが呼び出される
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`DisposableStack.prototype.adopt` のポリフィル (`core-js`)](https://core-js.io/docs/features/ecmascript/explicit-resource-management)
- [JavaScript のリソース管理](/ja/docs/Web/JavaScript/Guide/Resource_management)
- {{jsxref("DisposableStack")}}
- {{jsxref("DisposableStack.prototype.defer()")}}
- {{jsxref("DisposableStack.prototype.use()")}}

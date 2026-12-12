---
title: DisposableStack.prototype.use()
short-title: use()
slug: Web/JavaScript/Reference/Global_Objects/DisposableStack/use
l10n:
  sourceCommit: 11449f5f9b7c64af49c2a1c54e3332e473ace92b
---

**`use()`** は {{jsxref("DisposableStack")}} インスタンスのメソッドで、[破棄可能プロトコル](/ja/docs/Web/JavaScript/Guide/Resource_management)を実装する値をスタックに登録します。

## 構文

```js-nolint
use(value)
```

### 引数

- `value`
  - : スタックに登録する値です。`[Symbol.dispose]()` メソッドを持つか、`null` または `undefined` である必要があります。

### 返値

渡されたものと同じ `value`。

### 例外

- {{jsxref("TypeError")}}
  - : `value` が `null` または `undefined` ではなく、かつ `[Symbol.dispose]()` メソッドを持たない場合に発生します。
- {{jsxref("ReferenceError")}}
  - : スタックがすでに破棄されている場合に発生します。

## 解説

`use()` の主な目的は、{{jsxref("Statements/using", "using")}} 宣言と同等の方法で、破棄可能プロトコルを実装する値をスタックに登録することです。値が破棄可能プロトコルを実装していない（`[Symbol.dispose]()` メソッドを持たない）場合は、代わりに {{jsxref("DisposableStack/adopt", "adopt()")}} を使用し、リソースのクリーンアップメソッドを呼び出すコールバックを渡します。

リソースは宣言と同時に登録することが推奨されます。つまり、リソースを取得する式を別の文に切り出すのではなく、常に `use()` でラップしてください。

```js example-bad
using disposer = new DisposableStack();
const reader = stream.getReader();
disposer.use(reader);
```

## 例

### use() の使用

このコードは、{{domxref("ReadableStream")}} を {{domxref("ReadableStreamDefaultReader")}} 経由で使用します。リーダーは、ストリームのロックを同期的に解除する `[Symbol.dispose]()` メソッドを実装しているものとして、関数の完了時に自動的に閉じられます。

```js
{
  using disposer = new DisposableStack();
  const reader = disposer.use(stream.getReader());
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

- [`DisposableStack.prototype.use` のポリフィル (`core-js`)](https://core-js.io/docs/features/ecmascript/explicit-resource-management)
- [JavaScript のリソース管理](/ja/docs/Web/JavaScript/Guide/Resource_management)
- {{jsxref("DisposableStack")}}
- {{jsxref("DisposableStack.prototype.adopt()")}}
- {{jsxref("DisposableStack.prototype.defer()")}}

---
title: DisposableStack() コンストラクター
short-title: DisposableStack()
slug: Web/JavaScript/Reference/Global_Objects/DisposableStack/DisposableStack
l10n:
  sourceCommit: 9de14917b151f7db567a65d44c2685cea754b12a
---

**`DisposableStack()`** コンストラクターは、{{jsxref("DisposableStack")}} オブジェクトを作成します。

## 構文

```js-nolint
new DisposableStack()
```

> [!NOTE]
> `DisposableStack()` は [`new`](/ja/docs/Web/JavaScript/Reference/Operators/new) を使ってのみ構築できます。`new` を付けずに呼び出すと、{{jsxref("TypeError")}} が発生します。

### 引数

なし。

### 返値

新しい `DisposableStack` オブジェクト。

## 例

### DisposableStack の作成

```js
const disposer = new DisposableStack();
disposer.defer(() => console.log("Disposed!"));
disposer.dispose();
// ログ: Disposed!
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`DisposableStack` のポリフィル (`core-js`)](https://core-js.io/docs/features/ecmascript/explicit-resource-management)
- [JavaScript のリソース管理](/ja/docs/Web/JavaScript/Guide/Resource_management)

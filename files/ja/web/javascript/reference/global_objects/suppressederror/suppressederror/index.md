---
title: SuppressedError() コンストラクター
short-title: SuppressedError()
slug: Web/JavaScript/Reference/Global_Objects/SuppressedError/SuppressedError
l10n:
  sourceCommit: 9de14917b151f7db567a65d44c2685cea754b12a
---

**`SuppressedError()`** コンストラクターは {{jsxref("SuppressedError")}} オブジェクトを生成します。

## 構文

```js-nolint
new SuppressedError(error, suppressed)
new SuppressedError(error, suppressed, message)

SuppressedError(error, suppressed)
SuppressedError(error, suppressed, message)
```

> [!NOTE]
> `SuppressedError()` は [`new`](/ja/docs/Web/JavaScript/Reference/Operators/new) があってもなくても呼び出せます。どちらも新しい `SuppressedError` インスタンスを生成します。

### 引数

- `error`
  - : `suppressed` を抑制する原因となる新しいエラーです。
- `suppressed`
  - : 元々発生したエラーで、現在抑制されているものです。
- `message` {{optional_inline}}
  - : 抑制エラーの人間が読める任意の説明です。

> [!NOTE]
> `SuppressedError()` は、{{jsxref("Error/cause", "cause")}} の意味が `suppressed` と重複するため、{{jsxref("Error/Error", "Error()")}} や他のサブクラスのように `options` を受け入れません。

## 例

### SuppressedError の生成

```js
try {
  throw new SuppressedError(
    new Error("New error"),
    new Error("Original error"),
    "Hello",
  );
} catch (e) {
  console.log(e.suppressed); // Error: "Original error"
  console.log(e.error); // Error: "New error"
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`SuppressedError` のポリフィル (`core-js`)](https://core-js.io/docs/features/ecmascript/explicit-resource-management)

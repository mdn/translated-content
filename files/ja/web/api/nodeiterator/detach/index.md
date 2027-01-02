---
title: "NodeIterator: detach() メソッド"
short-title: detach()
slug: Web/API/NodeIterator/detach
l10n:
  sourceCommit: ca6052779ddca9f6d99665f12c39aa2d85d85733
---

{{APIRef("DOM")}}

**`NodeIterator.detach()`** メソッドは過去との互換性のためだけに残された無効な処理です。

元々は、走査対象の集合から {{domxref("NodeIterator")}} の関連付けを解除し、その集合が使用していたリソースを解放し、イテレーターの状態を `INVALID` に設定しました。このメソッドを呼び出した後は、`NodeIterator` のほかのメソッドを呼び出すと `INVALID_STATE_ERR` 例外が発生しました。

## 構文

```js-nolint
detach()
```

### 引数

なし。

### 返値

なし ({{jsxref("undefined")}})。

## 例

```js
const nodeIterator = document.createNodeIterator(
  document.body,
  NodeFilter.SHOW_ELEMENT,
  {
    acceptNode(node) {
      return NodeFilter.FILTER_ACCEPT;
    },
  },
);
nodeIterator.detach(); // イテレーターの関連付けを解除

nodeIterator.nextNode(); // INVALID_STATE_ERR 例外が発生
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- このメソッドが属するインターフェイス: {{domxref("NodeIterator")}}

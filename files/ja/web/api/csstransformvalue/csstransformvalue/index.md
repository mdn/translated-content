---
title: "CSSTransformValue: CSSTransformValue() コンストラクター"
short-title: CSSTransformValue()
slug: Web/API/CSSTransformValue/CSSTransformValue
l10n:
  sourceCommit: 53b1989260054e651bcf001bacee9b843b8ca9c8
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`CSSTransformValue()`** コンストラクターは、個々の座標変換オブジェクトのリストを表す、新しい {{domxref("CSSTransformValue")}} オブジェクトを作成します。

## 構文

```js-nolint
new CSSTransformValue(transforms)
```

### 引数

- `transforms`
  - : 反復処理を行う {{domxref("CSSTransformComponent")}} オブジェクトのリストです。

### 返値

新しい {{domxref("CSSTransformValue")}} です。

### 例外

- {{jsxref("TypeError")}}
  - : transforms が空の場合に発生します。

## 例

To do

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

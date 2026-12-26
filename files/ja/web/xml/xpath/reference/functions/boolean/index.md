---
title: boolean
slug: Web/XML/XPath/Reference/Functions/boolean
l10n:
  sourceCommit: 21ffee261cfb407bacc25d1f253a836e233f208b
---

`boolean` 関数は式を評価し、`true` または `false` を返します。

## 構文

```js-nolint
boolean( expression )
```

### 引数

- `expression`
  - : 評価する式です。式は論理値のほか、数値やノード集合を参照できます。

### 返値

`expression` を評価した結果の論理値 `true` または `false`。

## 解説

- 数値は、正のゼロ、負のゼロ、`NaN` の場合は `false` と評価されます。それ以外の場合は `true` と評価されます。
- ノード集合は、空でなければ `true` と評価されます。
- 文字列は、空文字列なら `false` と評価されます。それ以外の場合は `true` と評価されます。
- 4 つの基本型以外の型のオブジェクトは、その型に応じた方法で論理値に変換されます。

## 仕様書

[XPath 1.0 4.3](https://www.w3.org/TR/xpath-10/#function-boolean)<sup>(英語)</sup>

## Gecko の対応

対応済み。

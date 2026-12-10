---
title: math:lowest()
slug: Web/XML/EXSLT/Reference/math/lowest
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

`math:lowest()` は、指定されたノード集合の最小値（[`math:min()`](/ja/docs/Web/XML/EXSLT/Reference/math/min) を使用して計算した最小値）を持つノードを返します。

ノードの文字列値を数値に変換した値が最小値と等しい場合、この最小値を持ちます。

## 構文

```plain
math:lowest(nodeSet)
```

### 引数

- `nodeSet`
  - : 最小値を返すノード集合。

### 返値

[`math:min()`](/ja/docs/Web/XML/EXSLT/Reference/math/min) が返すノードのコピーで構成された結果ツリーの断片です。

## 仕様書

[EXSLT - MATH:LOWEST](https://exslt.github.io/math/functions/lowest/index.html)

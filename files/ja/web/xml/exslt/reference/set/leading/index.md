---
title: set:leading()
slug: Web/XML/EXSLT/Reference/set/leading
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

`set:leading()` は、もう一方のノード集合の最初のノードより前に位置するノードを、一方のノード集合から返します。

## 構文

```js-nolint
set:leading(nodeSet1, nodeSet2)
```

### 引数

- `nodeSet1`
  - : 2 番目のノード集合の最初のノードより前に位置するノードを探すノード集合。
- `nodeSet2`
  - : 比較対象のノード集合。

### 返値

`nodeSet2` の最初のノードより前に位置する値を持つ、`nodeSet1` のノードを含むノード集合。

> [!NOTE]
> `nodeSet2` の最初のノードが `nodeSet1` に含まれていない場合、空の集合が返されます。`nodeSet2` が空の場合、結果は `nodeSet1` になります。

## 仕様書

[EXSLT - SET:LEADING](https://exslt.github.io/set/functions/leading/index.html)

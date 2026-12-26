---
title: namespace-uri
slug: Web/XML/XPath/Reference/Functions/namespace-uri
l10n:
  sourceCommit: 636b90011532e3fd2cf9333aaf1754fdc8de7938
---

`namespace-uri` 関数は、指定されたノード集合内の最初のノードの名前空間 URI を表す文字列を返します。

## 構文

```plain
namespace-uri( [node-set] )
```

### 引数

- `node-set` （省略可）
  - : このノード集合内の最初のノードの名前空間 URI が返されます。引数を省略すると、現在のコンテキストノードが使用されます。

### 返値

指定されたノードが属する名前空間の URI を表す文字列です。

## 解説

- 指定されたノードが特定の名前空間を持たなければ、空文字列が返されます。
- 要素ノードおよび属性ノード以外のノードに対しては、常に空文字列が返されます。

## 仕様書

[XPath 1.0 4.1](https://www.w3.org/TR/xpath-10/#function-local-name)<sup>(英語)</sup>

## Gecko の対応

対応済み。

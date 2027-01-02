---
title: name
slug: Web/XML/XPath/Reference/Functions/name
l10n:
  sourceCommit: 636b90011532e3fd2cf9333aaf1754fdc8de7938
---

`name` 関数は、与えられたノード集合内の最初のノードの QName を表す文字列を返します。

## 構文

```plain
name( [node-set] )
```

### 引数

- `node-set` （省略可）
  - : このノード集合内の最初のノードの QName が返されます。引数を省略すると、現在のコンテキストノードが使用されます。

### 返値

ノードの QName を表す文字列です。

## 解説

- [QName](https://www.w3.org/TR/xml-names/#NT-QName)<sup>(英語)</sup>はノードの修飾名であり、名前空間接頭辞とローカル名が含まれます。

## 仕様書

[XPath 1.0 4.1](https://www.w3.org/TR/xpath-10/#function-local-name)<sup>(英語)</sup>

## Gecko の対応

対応済み。

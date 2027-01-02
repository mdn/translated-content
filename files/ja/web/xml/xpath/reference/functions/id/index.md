---
title: id
slug: Web/XML/XPath/Reference/Functions/id
l10n:
  sourceCommit: 636b90011532e3fd2cf9333aaf1754fdc8de7938
---

`id` 関数は渡された ID に一致するノードを探し、識別されたノードを格納するノード集合を返します。

## 構文

```plain
id( expression )
```

### 引数

- `expression`
  - : `expression` がノード集合ならば、そのノード集合内のそれぞれのノードの文字列値が個々の ID として扱われます。返されるノード集合は、それらの ID に対応するノードの集合です。
    `expression` が文字列、またはノード集合以外の型である場合、`expression` は空白で区切られた ID のリストとして扱われます。返されるノード集合は、それらの ID に対応するノードの集合です。

### 返値

与えられた単一または複数の ID によって識別された、単一または複数のノードを格納するノード集合です。

## 解説

- どの属性を ID として扱うかは、XML 文書の DTD によって決定されます。[XPath 1.0 5.2.1](https://www.w3.org/TR/xpath-10/#unique-id)<sup>(英語)</sup>を参照してください。

## 仕様書

[XPath 1.0 4.1](https://www.w3.org/TR/xpath-10/#function-id)<sup>(英語)</sup>

## Gecko の対応

部分的に対応。

---
title: local-name
slug: Web/XML/XPath/Reference/Functions/local-name
l10n:
  sourceCommit: 636b90011532e3fd2cf9333aaf1754fdc8de7938
---

`local-name` 関数は、与えられたノード集合内の最初のノードのローカル名 (local name) を表す文字列を返します。

## 構文

```plain
local-name( [node-set] )
```

### 引数

- `node-set`（省略可）
  - : このノード集合内の最初のノードのローカル名が返されます。引数を省略すると、現在のコンテキストノードが使用されます。

### 返値

文字列。

## 解説

- ローカル名は[展開名](https://www.w3.org/TR/xpath-10/#dt-expanded-name) (expanded-name) のローカル部分です。

## 仕様書

[XPath 1.0 4.1](https://www.w3.org/TR/xpath-10/#function-local-name)<sup>(英語)</sup>

## Gecko の対応

対応済み。

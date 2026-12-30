---
title: contains
slug: Web/XML/XPath/Reference/Functions/contains
l10n:
  sourceCommit: 636b90011532e3fd2cf9333aaf1754fdc8de7938
---

`contains` 関数は、第一引数の文字列に第二引数の文字列が含まれているかどうかを判定し、論理値 `true` または `false` を返します。

## 構文

```plain
contains(haystack, needle)
```

### 引数

- `haystack`
  - : 検索される文字列。
- `needle`
  - : `haystack` の部分文字列として検索する文字列。

### 返値

`haystack` に `needle` が含まれていれば `true`、そうでなければ `false`。

## 仕様書

[XPath 1.0 4.2](https://www.w3.org/TR/xpath-10/#function-contains)<sup>(英語)</sup>

## Gecko の対応

対応済み。

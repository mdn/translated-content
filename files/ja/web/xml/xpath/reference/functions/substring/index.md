---
title: substring
slug: Web/XML/XPath/Reference/Functions/substring
l10n:
  sourceCommit: 636b90011532e3fd2cf9333aaf1754fdc8de7938
---

`substring` 関数は与えられた文字列の一部を返します。

## 構文

```plain
substring(string, start)
substring(string, start, length)
```

### 引数

- `string`
  - : 評価する文字列。
- `start`
  - : `string` 内での部分文字列の開始位置。
- `length` {{optional_inline}}
  - : 部分文字列の長さです。
    省略すると、返される文字列には `start` の位置から `string` の最後までのすべての文字が格納されます。

### 返値

文字列です。

## 解説

他の XPath 関数と同様に、位置はゼロ始まりではありません。文字列内の最初の文字の位置は 1 であり、0 ではありません。

## 仕様書

[XPath 1.0 4.2](https://www.w3.org/TR/xpath-10/#function-substring)<sup>(英語)</sup>

## Gecko の対応

対応済み。

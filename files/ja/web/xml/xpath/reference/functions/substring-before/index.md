---
title: substring-before
slug: Web/XML/XPath/Reference/Functions/substring-before
l10n:
  sourceCommit: 7d55f113b5a05afe6ada6bb9b76bd3b0458f077d
---

`substring-before` 関数は、与えられた文字列内で、与えられた部分文字列よりも前にある部分の文字列を返します。

## 構文

```plain
substring-before( haystack, needle )
```

### 引数

- `haystack`
  - : 評価する文字列。この文字列の一部が返されます。
- `needle`
  - : 検索する文字列。`haystack` 内で最初に見つかった `needle` より前にあるすべての文字が返されます。

### 返値

文字列です。

## 例

| XPath の例                      | 出力             |
| ------------------------------- | ---------------- |
| `substring-before('aa-bb','-')` | `aa`             |
| `substring-before('aa-bb','a')` | `(empty string)` |
| `substring-before('aa-bb','b')` | `aa-`            |
| `substring-before('aa-bb','q')` | (空文字列)       |

## 仕様書

[XPath 1.0 4.2](https://www.w3.org/TR/xpath-10/#function-substring-before)<sup>(英語)</sup>

## Gecko の対応

対応済み。

---
title: str:tokenize()
slug: Web/XML/EXSLT/Reference/str/tokenize
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

`str:tokenize()` は、分割位置を決定する区切り文字の集合を使用して文字列を分割し、分割後の文字列を含むノード集合を返します。

## 構文

```plain
str:tokenize(string, delimiters)
```

### 引数

- `string`
  - : トークン化する文字列。
- `delimiters`
  - : トークン化の際に、この文字列内のそれぞれの文字を単語の区切り文字として使用します。

### 返値

`string` の各トークンを一つずつ含む `token` 要素からなるノード集合。

## 例

```plain
str:tokenize('2007-09-14-03T11:40:23', '-T:')
```

次のようなノード集合を返します。

```xml
<token>2007</token>
<token>09</token>
<token>14</token>
<token>11</token>
<token>40</token>
<token>23</token>
```

## 仕様書

[EXSLT - STR:TOKENIZE](https://exslt.github.io/str/functions/tokenize/index.html)

## 関連情報

- [`str:split()`](/ja/docs/Web/XML/EXSLT/Reference/str/split)

---
title: str:split()
slug: Web/XML/EXSLT/Reference/str/split
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

`str:split()` は、分割位置を決定するパターン文字列を使用して文字列を分割し、分割後の文字列を含むノード集合を返します。

## 構文

```plain
str:split(string, pattern)
```

### 引数

- `string`
  - : 分割対象の文字列。
- `pattern`
  - : 文字列を分割する位置を示すパターン。

### 返値

`string` の一つずつのトークンを含む `token` 要素からなるノード集合。

## 例

```plain
str:split('book, phone, computer, chair', ', ')
```

次のようなノード集合を返します。

```xml
<token>book</token>
<token>phone</token>
<token>computer</token>
<token>chair</token>
```

## 仕様書

[EXSLT - STR:SPLIT](https://exslt.github.io/str/functions/split/index.html)

## 関連情報

- [`str:tokenize()`](/ja/docs/Web/XML/EXSLT/Reference/str/tokenize)

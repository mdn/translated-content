---
title: format-number
slug: Web/XML/XPath/Reference/Functions/format-number
l10n:
  sourceCommit: 636b90011532e3fd2cf9333aaf1754fdc8de7938
---

`format-number` 関数は数値を評価し、指定された書式で数値を表す文字列を返します。

## 構文

```plain
format-number(number, pattern)
format-number(number, pattern, decimalFormat)
```

### 引数

- `number`
  - : 書式化する数値。
- `pattern`
  - : Java の [DecimalFormat](https://docs.oracle.com/javase/8/docs/api/java/text/DecimalFormat.html) クラスの書式にした文字列。
- `decimalFormat` （省略可）
  - : 使用する数値書式を定義する [`xsl:decimal-format`](/ja/docs/Web/XML/XSLT/Reference/Element/decimal-format) 要素の名前。省略すると、デフォルトの十進形式が使用されます。

### 返値

新しい書式の数値を表す文字列です。

## 解説

この関数は XPath への XSLT 固有の追加です。コア XPath 関数ライブラリーの一部ではありません。

## 仕様書

[XSLT 1.0 12.3](https://www.w3.org/TR/xslt-10/#function-format-number)<sup>(英語)</sup>

## Gecko の対応

対応済み。

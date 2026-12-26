---
title: translate
slug: Web/XML/XPath/Reference/Functions/translate
l10n:
  sourceCommit: 9cf4a4a7b55770b266b9f2b72283eab1a5e42de5
---

`translate` 関数は、文字列と文字の変換規則を評価し、変換後の文字列を返します。

## 構文

```plain
translate(string, abc, XYZ)
```

### 引数

- `string`
  - : 評価する文字列。
- `abc`
  - : 置換の対象となる文字を格納した文字列。
- `XYZ`
  - : 置換に使用する文字を格納した文字列。`XYZ` の先頭文字は、`string` 内に現れる `abc` の先頭文字すべてを置き換えます。

### 返値

変換された文字列。

## 解説

`string` 内のすべての文字について、`abc` にその文字が含まれている場合、`XYZ` 内の同じ位置にある文字で置き換えます。`abc` にその文字が含まれていない場合は、その文字をそのまま維持します。

- `abc` が `XYZ` より長い場合、`abc` の末尾に余分にある文字は空文字列に対応付けられます（つまり、元の文字列から削除されます）。
- `XYZ` に `abc` より多くの文字が含まれている場合、余分な文字は無視されます。
- `abc` 内に同じ文字が複数回現れる場合、最初の出現位置が置換文字を決定します。

`translate()` は正規表現や文字列置換関数ではなく、文字単位の置換関数です。`abc` と `XYZ` の文字列は部分文字列ではなく、「文字の暗号」です。そのため、上記のいずれかのケースに該当する場合は、この関数を正しく使用できていない可能性があります（特定の文字を削除する目的で `abc` を長くする場合を除く）。

次の置換では、期待通り `The quick red fox` とはならず、代わりに `The quick red fdx` が返ります。

```xml example-bad
<xsl:value-of select="translate('The quick brown fox', 'brown', 'red')" />
```

## 例

### 大文字・小文字変換に `translate()` を使用

XPath では、大文字と小文字の変換において、`translate` 関数がすべての言語において十分な解決策ではないと注記されています。将来の XPath バージョンでは、大文字と小文字の変換用の関数が追加される可能性があります。

しかし、現在では文字列を大文字または小文字に変換できる最も近い関数です。

```xml
<xsl:value-of select="translate('The quick brown fox.', 'abcdefghijklmnopqrstuvwxyz', 'ABCDEFGHIJKLMNOPQRSTUVWXYZ')" />
```

出力

```plain
THE QUICK BROWN FOX.
```

## 仕様書

[XPath 1.0 4.2](https://www.w3.org/TR/xpath-10/#function-translate)<sup>(英語)</sup>

## Gecko の対応

対応済み。

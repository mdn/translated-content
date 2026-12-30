---
title: unparsed-entity-url
slug: Web/XML/XPath/Reference/Functions/unparsed-entity-url
l10n:
  sourceCommit: 636b90011532e3fd2cf9333aaf1754fdc8de7938
---

`unparsed-entity-url()` 関数は、指定された名前を持つ解析されていないエンティティの URI を返します。これは、ソース文書の DTD で参照される非 XML データです。

## 構文

```plain
string unparsed-entity-url(string)
```

### 引数

解析されていないエンティティの名前。引数が文字列でない場合は、`string()` 関数の規則を使用して変換します。名前は XML 名でなければなりません。

### 返値

存在する場合は DTD から取得した未解析エンティティの URI、それ以外の場合は空文字列です。

## 仕様書

[XSLT 1.0 12.4](https://www.w3.org/TR/xslt-10/#function-unparsed-entity-uri)<sup>(英語)</sup>

## Gecko の対応

未対応。

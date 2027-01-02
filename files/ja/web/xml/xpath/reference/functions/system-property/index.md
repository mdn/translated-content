---
title: system-property
slug: Web/XML/XPath/Reference/Functions/system-property
l10n:
  sourceCommit: 636b90011532e3fd2cf9333aaf1754fdc8de7938
---

`system-property` 関数は、指定されたシステムプロパティを表すオブジェクトを返します。

## 構文

```plain
system-property(name)
```

### 引数

- `name` （省略可）
  - : システムプロパティの名前。引数は QName である文字列に評価される必要があります。QName は、式のスコープ内の名前空間宣言を使用して名前に展開されます。`system-property` 関数は、名前によって識別されるシステムプロパティの値を表すオブジェクトを返します。そのようなシステムプロパティがない場合は、空文字列を返す必要があります。

### 返値

指定されたシステムプロパティを表すオブジェクト。

## 解説

- xsl:version: プロセッサーによって実装された XSLT のバージョンを示す数字。このドキュメントで指定されているバージョンの XSLT を実装している XSLT プロセッサーの場合、これは 1.0 です
- xsl:vendor: XSLT プロセッサーのベンダーを識別する文字列
- xsl:vendor-url: XSLT プロセッサーのベンダーを識別する URL を含む文字列。通常これはベンダーのウェブサイトのホストページ (ホームページ) です

## 仕様書

[XSLT 1.0 12.4](https://www.w3.org/TR/xslt-10/#function-system-property)<sup>(英語)</sup>

## Gecko の対応

対応済み。

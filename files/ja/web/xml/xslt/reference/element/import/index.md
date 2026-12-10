---
title: <xsl:import>
slug: Web/XML/XSLT/Reference/Element/import
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

`<xsl:import>` 要素はあるスタイルシートの内容を別のスタイルシートにインポートするための最上位要素です。一般に、インポートしたスタイルシートの内容は、インポートするスタイルシートの内容よりもインポートの優先度が低くなります。これは `<xsl:include>` とは対照的です。ここでインクルードされたスタイルシートの内容は、インクルードするスタイルシートの内容とまったく同じです。

## 構文

```xml
<xsl:import href=URI />
```

### 必須属性

- `href`
  - : インポートするスタイルシートの URI を指定します。

### 任意属性

なし

### 種類

最上位で、インポートスタイルシートの `<xsl:stylesheet>` または `<xsl:transform>` の他の子の前に現れる必要があります。

## 仕様書

XSLT, section 2.6.2.

## Gecko の対応

ほぼ対応していますが、 Mozilla 1.0 では最上位の変数と引数に関するいくつかの問題があります。

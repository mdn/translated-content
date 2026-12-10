---
title: <xsl:include>
slug: Web/XML/XSLT/Reference/Element/include
l10n:
  sourceCommit: 984f72a0a11fea5595e1fbecc5de2d7f4b2628f5
---

`<xsl:include>` 要素はあるスタイルシートの内容を別のスタイルシートにマージします。`<xsl:import>` の場合とは異なり、インクルードされたスタイルシートの内容はインクルードするスタイルシートの内容とまったく同じです。

## 構文

```xml
<xsl:include href=URI />
```

### 必須属性

- `href`
  - : 含めるスタイルシートの URI を指定します。

### 任意属性

なし。

### 種類

最上位で、`<xsl:stylesheet>` または `<xsl:transform>` の子として任意の順序で現れることがあります。

## 仕様書

XSLT, section 2.6.1.

## Gecko の対応

対応済み。

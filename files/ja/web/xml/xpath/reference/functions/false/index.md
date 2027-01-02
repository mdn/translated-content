---
title: "false"
slug: Web/XML/XPath/Reference/Functions/false
l10n:
  sourceCommit: 636b90011532e3fd2cf9333aaf1754fdc8de7938
---

`false` 関数は論理値 false を返します。

## 構文

```plain
false()
```

### 返値

論理値 `false` です。

## 解説

この関数は比較の一部として役立ちます。

```xml
<xsl:if test="boolean((1 &gt; 2) = false())">
  The expression evaluates as true
</xsl:if>
```

## 仕様書

[XPath 1.0 4.3](https://www.w3.org/TR/xpath-10/#function-false)<sup>(英語)</sup>

## Gecko の対応

対応済み。

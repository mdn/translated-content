---
title: "Document: xmlEncoding プロパティ"
short-title: xmlEncoding
slug: Web/API/Document/xmlEncoding
l10n:
  sourceCommit: ae380dd2b211ab497e064d4074ff81e71cb91a00
---

{{APIRef("DOM")}}

**`xmlEncoding`** は {{domxref("Document")}} インターフェイスの読み取り専用プロパティで、XML 宣言によって決定されたエンコード方式を返します。未指定または不明の場合は `null` となります。

> [!WARNING]
> この属性を使用しないでください。この属性は DOM Level 4 仕様から除去され、Firefox 10.0 で対応がなくなりました。

以下の XML 宣言を想像してください。

```xml
<?xml version="1.0" encoding="UTF-16"?>
```

こうすると、結果は "UTF-16" になります。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

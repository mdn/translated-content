---
title: Processing instruction (処理命令)
slug: Glossary/Processing_instruction
l10n:
  sourceCommit: 58d3bad21ea0eb40b041258dd92f3b14351594c5
---

**処理命令 (processing instruction)** は、{{glossary("HTML")}} または {{glossary("XML")}} の{{glossary("Element", "要素")}}に、特定のアプリケーションを対象とした命令を追加するものです。その命令を認識できないアプリケーションは、無視することができます。

処理命令は `<?` で始まり `?>` で終わります（ただし HTML のみ、`>` だけで終わることもあります）。中には `target`（名前）が含まれ、その間に1つ以上の属性を含むこともできます。対応していないブラウザーでは、処理命令はコメントとして解釈され、DOM ツリーでは {{domxref("Comment")}} オブジェクトとして表されます。

## XML の例

XML では、XML の描画方法を説明するスタイルシートを含めることができます。

```xml
<?xml-stylesheet href="styles.css"?>
```

## HTML の例

HTML では、処理命令は [`<template for>` を使ったパッチ適用](/ja/docs/Web/HTML/Reference/Elements/template#out-of-order_patching) を可能にするために導入されました。

```xml
<body>
  <div>
    <?start name="placeholder">
    Loading...
    <?end>
  </div>
  ...
  <template for="placeholder">
    Lorem Ipsum...
  </template>
  ...
</body>
```

処理命令は入れ子構造を作りません（フラットな構造です）。上の例で `Loading...` がインデントされていないのはそのためです。

## 関連情報

- {{domxref("ProcessingInstruction")}}
- {{domxref("Comment")}}

---
title: Expando
slug: Glossary/Expando
l10n:
  sourceCommit: 2547f622337d6cbf8c3794776b17ed377d6aad57
---

expando プロパティとは、{{glossary("JavaScript")}} を使って {{glossary("DOM")}} ノードに追加されたプロパティです。このプロパティは、その{{glossary("object", "オブジェクト")}}の DOM 仕様書には含まれていません。

```js
window.document.foo = 5; // foo は expando
```

この用語は、オブジェクト本来の目的を考慮せずに追加されたプロパティにも使われます。たとえば、{{glossary("Array", "配列")}}に追加された数値以外の名前付きプロパティなどです。

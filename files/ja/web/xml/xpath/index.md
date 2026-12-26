---
title: XPath
slug: Web/XML/XPath
l10n:
  sourceCommit: 636b90011532e3fd2cf9333aaf1754fdc8de7938
---

XPath は XML Path Language の略称です。XML ではない構文を使用して、[XML](/ja/docs/Web/XML/Guides/XML_introduction) 文書のさまざまな部分を柔軟に指し示すことができます。また、文書内の指定したノードがパターンに一致するかどうかを検査することもできます。

XPath は主に [XSLT](/ja/docs/Web/XML/XSLT) で使用されますが、[HTML](/ja/docs/Web/HTML) や [SVG](/ja/docs/Web/SVG) など、XML に似た言語の文書の [DOM](/ja/docs/Web/API/Document_Object_Model) を {{DOMxRef("XPathExpression")}} を使用してたどることもできます。その場合は、{{DOMxRef("Document.getElementById()")}} や {{DOMxRef("Document.querySelectorAll()")}} メソッド、{{DOMxRef("Node.childNodes")}} プロパティ、その他の DOM コア機能に頼るよりもはるかに強力な方法になります。

XPath は XML 文書の階層構造を辿るために（URL のような）パス表記を使います。また、URI や XML 属性値の中で使えるように非 XML 構文を採用しています。

## ガイド

[XPath ガイド](/ja/docs/Web/XML/XPath/Guides)では、実用的なスニペットと、JavaScript で XPath を使用する方法を紹介します。

- [JavaScript からの XPath 利用入門](/ja/docs/Web/XML/XPath/Guides/Introduction_to_using_XPath_in_JavaScript)
  - : XSLT 以外で XPath を使用する方法です。
- [XPath スニペット](/ja/docs/Web/XML/XPath/Guides/Snippets)
  - : 独自のコードで使用できる JavaScript ユーティリティ関数で、XPath API に基づいています。

## リファレンス

[XPath リファレンス](/ja/docs/Web/XML/XPath/Reference)では、MDN に掲載されているすべての XPath 軸と関数を紹介します。

- [XPath:Axes](/ja/docs/Web/XML/XPath/Reference/Axes)
  - : XPath 仕様で定められている軸 (Axis) の一覧とその定義。軸はノード間の関係性を記述するのに使われます。
- [XPath:Functions](/ja/docs/Web/XML/XPath/Reference/Functions)
  - : コア XPath 関数及び XSLT 固有の追加 XPath 関数の一覧とその定義。

## 関連情報

- [XSLT](/ja/docs/Web/XML/XSLT), [XML](/ja/docs/Web/XML), [DOM](/ja/docs/Web/API/Document_Object_Model)
- [XSLT による XML の変換](/ja/docs/Web/XML/XSLT/Guides/Transforming_XML_with_XSLT)
- [CSS セレクターと XPath の比較](/ja/docs/Web/XML/XPath/Guides/Comparison_with_CSS_selectors)
- [What is XSLT?](https://www.xml.com/pub/a/2000/08/holman/) - XSLT と XPath の予備知識がない人を対象に、その背景や構造、概念、初歩的な専門用語を紹介する広範囲な入門ガイド - xml.com (2000)<sup>(英語)</sup>
- [XPath tester](https://extendsclass.com/xpath-tester.html) - オンラインの XPath ビルダー／デバッガー<sup>(英語)</sup>

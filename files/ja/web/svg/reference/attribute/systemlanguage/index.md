---
title: systemLanguage
slug: Web/SVG/Reference/Attribute/systemLanguage
l10n:
  sourceCommit: 9ac8d4f4ed0eb2f329e605329afeb51754c7fa79
---

**`systemLanguage`** 属性は、対応する言語タグのリストを表します。このリストは、ユーザー設定で定義された言語と照合されます。

この属性は、以下の SVG 要素で使用できます。

- {{SVGElement("a")}}
- {{SVGElement("animate")}}
- {{SVGElement("animateMotion")}}
- {{SVGElement("animateTransform")}}
- {{SVGElement("circle")}}
- {{SVGElement("clipPath")}}
- {{SVGElement("defs")}}
- {{SVGElement("ellipse")}}
- {{SVGElement("foreignObject")}}
- {{SVGElement("g")}}
- {{SVGElement("image")}}
- {{SVGElement("line")}}
- {{SVGElement("mask")}}
- {{SVGElement("path")}}
- {{SVGElement("pattern")}}
- {{SVGElement("polygon")}}
- {{SVGElement("polyline")}}
- {{SVGElement("rect")}}
- {{SVGElement("set")}}
- {{SVGElement("svg")}}
- {{SVGElement("switch")}}
- {{SVGElement("text")}}
- {{SVGElement("textPath")}}
- {{SVGElement("tspan")}}
- {{SVGElement("use")}}

## 使用上のメモ

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">値</th>
      <td><code>&#x3C;language-tags></code></td>
    </tr>
    <tr>
      <th scope="row">デフォルト値</th>
      <td><em>なし</em></td>
    </tr>
    <tr>
      <th scope="row">アニメーション</th>
      <td>不可</td>
    </tr>
  </tbody>
</table>

- `<language-tags>`
  - : 値はカンマ区切りのトークン集合で、各トークンは有効な {{glossary("BCP 47 language tag", "BCP 47 言語タグ")}}でなければなりません。

`systemLanguage` は、{{SVGElement("switch")}} 要素と組み合わせて使用されることがよくあります。その他の状況で使用した場合、この属性は指定された要素をレンダリングするかどうかの単純なスイッチとして機能します。

> [!NOTE]
> `<switch>` 内に複数の代替言語オブジェクトがあり、どれにも一致しない場合、コンテンツが表示されない状況が発生することがあります。したがって、このような `<switch>` の末尾には、どのような場合にも受け入れられる「包括的な」選択肢を含めることを推奨します。

ユーザー設定で示された言語タグのいずれかが、この属性の値に指定された言語タグの大文字・小文字を区別しない一致または接頭辞（ハイフン "-" で続く）と一致する場合、この属性は "true" に評価されます。それ以外の場合は "false" に評価されます。

> [!NOTE]
> 接頭辞一致の規則は、特定のタグを持つ言語をユーザーが理解できる場合、そのタグを接頭辞として持つすべての言語も理解できることを意味するものではありません。

属性が存在しない場合、暗黙的に "true" に評価されます。ヌル文字列または空文字列を指定した場合、属性は "false" に評価されます。

その場合、接頭辞規則によって接頭辞タグを使用できます。

複数の対象者向けのコンテンツでは、複数の言語を列挙できます。たとえば、マオリ語の原文と英語版を同時に提示するコンテンツでは、次の指定を使用します。

```html
<text systemLanguage="mi, en"><!-- コンテンツをここに記述 --></text>
```

ただし、`systemLanguage` のテスト属性が配置されたオブジェクト内に複数の言語が存在するだけでは、それが複数の言語を使う対象者向けであるとは限りません。たとえば、英語を読める対象者向けの初心者向けラテン語教材 "A First Lesson in Latin" のようなコンテンツがあります。この場合、属性には `en` のみを含めるべきです。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{SVGAttr("requiredExtensions")}}

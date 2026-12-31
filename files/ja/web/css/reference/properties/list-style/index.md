---
title: "`list-style` プロパティ"
short-title: list-style
slug: Web/CSS/Reference/Properties/list-style
l10n:
  sourceCommit: c2375c58cf5a6f0fd7053f3cee7cba8bd88a2bbe
---

**`list-style`** は [CSS](/ja/docs/Web/CSS) の[一括指定プロパティ](/ja/docs/Web/CSS/Guides/Cascade/Shorthand_properties)で、リストのすべてのスタイルプロパティを設定します。

{{InteractiveExample("CSS デモ: list-style")}}

```css interactive-example-choice
list-style: square;
```

```css interactive-example-choice
list-style: inside;
```

```css interactive-example-choice
list-style: url("/shared-assets/images/examples/rocket.svg");
```

```css interactive-example-choice
list-style: none;
```

```css interactive-example-choice
list-style: georgian inside url("/shared-assets/images/examples/rocket.svg");
```

```css interactive-example-choice
list-style: georgian outside url("/non-existent.svg");
```

```html interactive-example
<section class="default-example" id="default-example">
  <div>
    <p>NASA の有名なミッション</p>
    <ul class="transition-all" id="example-element">
      <li>Apollo</li>
      <li>Hubble</li>
      <li>Chandra</li>
      <li>Cassini-Huygens</li>
      <li>Spitzer</li>
    </ul>
  </div>
</section>
```

```css interactive-example
.default-example {
  font-size: 1.2rem;
}

#example-element {
  width: 100%;
  background: #be094b;
  color: white;
}

section {
  text-align: left;
  flex-direction: column;
}

hr {
  width: 50%;
  color: lightgray;
  margin: 0.5em;
}

.note {
  font-size: 0.8rem;
}

.note a {
  color: #009e5f;
}

@counter-style space-counter {
  symbols: "\1F680" "\1F6F8" "\1F6F0" "\1F52D";
  suffix: " ";
}
```

## 構成要素のプロパティ

このプロパティは以下の CSS プロパティの一括指定です。

- {{cssxref("list-style-image")}}
- {{cssxref("list-style-position")}}
- {{cssxref("list-style-type")}}

## 構文

```css
/* type */
list-style: square;

/* image */
list-style: url("../img/shape.png");

/* position */
list-style: inside;

/* 2 つの値 */
list-style: georgian outside;
list-style: url("img/pip.svg") inside;

/* 3 つの値 */
list-style: lower-roman url("img/shape.png") outside;

/* キーワード値 */
list-style: none;

/* グローバル値 */
list-style: inherit;
list-style: initial;
list-style: revert;
list-style: revert-layer;
list-style: unset;
```

`list-style` プロパティは 1 つ、2 つ、3 つの値を任意の順序で指定します。 {{cssxref("list-style-type")}} と {{cssxref("list-style-image")}} が両方とも設定された場合、 `list-style-type` は画像が利用できない場合の予備として使用されます。

### 値

- {{cssxref("list-style-type")}}
  - : `<counter-style>`、{{cssxref("string")}}、`none` のいずれかです。一括指定で省略された場合は、既定値の `disc` に設定されます。 {{cssxref("list-style-type")}} を参照して下さい。
- {{cssxref("list-style-image")}}
  - : {{cssxref("image")}} または `none` です。省略された場合は、既定値の `none` に設定されます。 {{cssxref("list-style-image")}} を参照して下さい。
- {{cssxref("list-style-position")}}
  - : `inside` か `outside` のどちらかです。省略された場合は、既定値の `outside` に設定されます。
- `none`
  - : リストスタイルは使用されません。

## 解説

`list-style` プロパティは、リストアイテムの表示方法をカスタマイズします。このプロパティの値は、{{HTMLElement("li")}} 要素や `{{cssxref("display")}}: list-item;` が設定された要素を含むリストアイテムに適用されます。

### リストスタイルの継承

個別指定プロパティの {{cssxref("list-style-type")}} は継承されるため、親要素（通常は {{HTMLElement("ol")}} または {{HTMLElement("ul")}}）に `list-style` を設定すると、そのリストアイテムに同じリストスタイルを適用できます。ただし、ユーザーエージェントスタイルシートは `<ul>`、`<ol>`、{{HTMLElement("menu")}} 要素に `list-style-type` を設定するため、入れ子のリストは祖先リストの `list-style` を継承せず、これらの既定値を使用します。{{cssxref("list-style-position")}} と {{cssxref("list-style-image")}} の値は、通常、入れ子のリストに継承されます。入れ子のリストにもマーカー型を継承させるには、入れ子のリスト要素に `list-style` または `list-style-type` の値として `inherit` を設定します。

例えば、次のような場合です。

```html live-sample___list-style-inherit
<ul>
  <li>One</li>
  <li>Two</li>
  <li>
    Three
    <ul>
      <li>Four</li>
      <li>Five</li>
      <li>Six</li>
    </ul>
  </li>
</ul>
```

外側のリストにカスタムスタイルが設定されています。

```css live-sample___list-style-inherit
body > ul {
  list-style: square;
}
```

内側のリストは、`inherit` を設定しない限りカスタムスタイルを継承しません。

```css live-sample___list-style-inherit
ul ul {
  list-style: inherit;
}
```

{{embedlivesample("list-style-inherit", "100%", "200")}}

## アクセシビリティ

Safari では、 `list-style` 値が `none` である場合、それが {{HTMLElement("nav")}} のナビゲーション要素内に含まれていない限り、順序付きリストまたは順序なしリストをアクセシビリティツリー内のリストとして認識しません。これは[意図的な動作](https://webkit.org/b/170179#c1)であり、バグと認識されていません。

リストを確実にリストとしてアナウンスするようにするには、 [`role="list"`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/list_role) を {{HTMLElement("ol")}} および {{HTMLElement("ul")}} 要素に設定しておください。特に、このリストが `<nav>` に含まれていない場合はなおさらです。これによって、デザインに影響を与えることなく、リストの意味を回復することができます。

```html
<ul role="list">
  <li>アイテム</li>
  <li>他のアイテム</li>
</ul>
```

ARIA `role` がコードに適さない場合は、代わりに CSS を使用することができます。各リストアイテムの前に、テキストや画像などの空ではない[擬似コンテンツ](/ja/docs/Web/CSS/Reference/Properties/content)を追加すると、リストの意味を復元できますが、視覚的な外観に影響します。 Safari は、追加された擬似コンテンツがアクセシビリティのあるコンテンツとして十分かどうかを判断し、十分であればリストの意味を復元します。通常、 Safari はテキストと画像で十分であるとみなします。そのため、以下に示す `content: "+ ";` が機能します（ただし、デザインに影響を与えないようにするには、追加のスタイル設定が必要です）。

```css
ul {
  list-style: none;
}

ul li::before {
  content: "+ ";
}
```

`content: "";` （空文字列）の宣言は無視されます。また、 `content` の値は `content: " ";` のように空白だけの場合も無視されます。

これらの CSS による回避策は HTML での解決ができない場合のみに使用してください。また、ユーザーの使い勝手に悪影響を与えないことをテストした後にのみ使用してください。

- ['Fixing' Lists](https://www.scottohara.me/blog/2019/01/12/lists-and-safari.html) (2023)
- [VoiceOver and list-style-type: none](https://gerardkcohen.me/writing/2017/voiceover-list-style-type.html) (2017)
- [MDN "WCAG を理解する ― ガイドライン 1.3 の解説"](/ja/docs/Web/Accessibility/Guides/Understanding_WCAG/Perceivable#ガイドライン_1.3_—_さまざまな方法で提示できるコンテンツの作成)
- [Understanding success criterion 1.3.1: Info and relationships | WCAG 2.1](https://www.w3.org/WAI/WCAG21/Understanding/info-and-relationships.html)

## 公式定義

{{cssinfo}}

## 形式文法

{{csssyntax}}

## 例

### リストスタイルの種類と位置の設定

#### HTML

```html live-sample___setting_list_style_type_and_position
リスト 1
<ul class="one">
  <li>リストアイテム 1</li>
  <li>リストアイテム 2</li>
  <li>リストアイテム 3</li>
</ul>
リスト 2
<ul class="two">
  <li>リストアイテム A</li>
  <li>リストアイテム B</li>
  <li>リストアイテム C</li>
</ul>
```

#### CSS

```css live-sample___setting_list_style_type_and_position
.one {
  list-style: circle;
}

.two {
  list-style: square inside;
}
```

#### 例

{{EmbedLiveSample('Setting_list_style_type_and_position', 'auto', 240)}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- 構成要素のプロパティ: {{Cssxref("list-style-type")}}、{{Cssxref("list-style-image")}}、{{Cssxref("list-style-position")}}
- {{cssxref("::marker")}} 擬似要素
- [CSS リストとカウンター](/ja/docs/Web/CSS/Guides/Lists)モジュール
- [CSS カウンタースタイル](/ja/docs/Web/CSS/Guides/Counter_styles)モジュール

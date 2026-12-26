---
title: "`list-style-image` プロパティ"
short-title: list-style-image
slug: Web/CSS/Reference/Properties/list-style-image
l10n:
  sourceCommit: 880c2c4b113c6fe127ca3ae3603a56ef7a2eb9a6
---

**`list-style-image`** は [CSS](/ja/docs/Web/CSS) のプロパティで、リストアイテムのマーカーとして使われる画像を設定します。

ふつうは一括指定の {{ cssxref("list-style") }} を使ったほうが便利です。

{{InteractiveExample("CSS デモ: list-style-image")}}

```css interactive-example-choice
list-style-image: url("/shared-assets/images/examples/rocket.svg");
```

```css interactive-example-choice
list-style-image: none;
```

```html interactive-example
<section class="default-example" id="default-example">
  <div>
    <p>NASA の有名なミッション</p>
    <ul class="transition-all unhighlighted" id="example-element">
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

> [!NOTE]
> このプロパティはリストアイテム、つまり、`{{cssxref("display")}}: list-item;` が指定された要素に対して適用されます。[デフォルトでは](https://html.spec.whatwg.org/multipage/rendering.html#lists)、 {{HTMLElement("li")}} 要素があります。このプロパティは継承されるので、親要素（通常は {{HTMLElement("ol")}} や {{HTMLElement("ul")}}）に設定することで、すべてのリストアイテムに適用することができます。

## 構文

```css
/* キーワード値 */
list-style-image: none;

/* <url>  値 */
list-style-image: url("star-solid.gif");

/* 有効な画像値 */
list-style-image: linear-gradient(to left bottom, red, blue);

/* グローバル値 */
list-style-image: inherit;
list-style-image: initial;
list-style-image: revert;
list-style-image: revert-layer;
list-style-image: unset;
```

### 値

このプロパティは、以下の一覧から選んだ値を 1 つ指定します。

- {{cssxref("image")}}
  - : マーカーとして使う有効な画像です。
- `none`
  - : 画像をマーカーとして使用しないことを指定します。この値が設定された場合、代わりに {{ Cssxref("list-style-type") }} で定義されたマーカーが使われます。これは、{{cssxref("list-style")}} のデフォルト値です。

## 公式定義

{{cssinfo}}

## 形式文法

{{csssyntax}}

## 例

### url 値の使用

この例では、{{cssxref("url_value", "&lt;url&gt;")}} 値を使用して星印をマーカーに指定しています。

#### HTML

```html
<ul>
  <li>アイテム 1</li>
  <li>アイテム 2</li>
</ul>
```

#### CSS

```css
ul {
  list-style-image: url("star-solid.gif");
}
```

#### 結果

{{ EmbedLiveSample('Using_a_url_value') }}

### グラデーションの使用

この例では [CSS グラデーション](/ja/docs/Web/CSS/Guides/Images/Using_gradients)をマーカーとして使用しており、{{cssxref("gradient/linear-gradient", "linear-gradient()")}} 関数で作成しています。

#### HTML

```html
<ul>
  <li>アイテム 1</li>
  <li>アイテム 2</li>
</ul>
```

#### CSS

```css
ul {
  font-size: 200%;
  list-style-image: linear-gradient(to left bottom, red, blue);
}
```

#### 結果

{{ EmbedLiveSample('Using_a_gradient') }}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{Cssxref("list-style")}} 一括指定プロパティ
- {{Cssxref("list-style-type")}} プロパティ
- {{Cssxref("list-style-position")}} プロパティ
- {{cssxref("::marker")}} 擬似要素
- [CSS リストとカウンター](/ja/docs/Web/CSS/Guides/Lists)モジュール
- [CSS カウンタースタイル](/ja/docs/Web/CSS/Guides/Counter_styles)モジュール

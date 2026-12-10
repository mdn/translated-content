---
title: 全称セレクター
slug: Web/CSS/Reference/Selectors/Universal_selectors
l10n:
  sourceCommit: 7484d45816002fbf082a59c5d95c38a1eb2b2e4b
---

CSS の**全称セレクター** (universal selector) (`*`) は、すべての種類の要素に一致します。

```css
/* すべての要素を選択 */
* {
  color: green;
}
```

全称セレクターは、特殊な[要素型セレクター](/ja/docs/Web/CSS/Reference/Selectors/Type_selectors)であり、{{CSSXref("@namespace")}} を使用して名前空間を付けることができます。これは、複数の名前空間を含む文書、例えば HTML とインライン SVG または MathML、または複数の語彙が混在した XML などを扱うのに有用です。

- `ns|*` - 名前空間 _ns_ の中ですべての要素に一致します
- `*|*` - すべての要素に一致します
- `|*` - 名前空間が宣言されていないすべての要素に一致します

> [!NOTE]
> 全称セレクター (`*`) は**要素のみ**に一致します。
> これ自体では擬似要素に直接一致**しません**。
>
> 例えば、ページ上のすべての {{cssxref("::before")}} 擬似要素に一致させるには、`*::before` のようなセレクターを使用する必要があります。これは、`*` がすべての要素に一致し、`::before` 擬似要素がすべての要素で利用できるためうまくいきます。

## 構文

```css
* { スタイルプロパティ }
```

アスタリスクは単純セレクターを伴う場合に省略可能です。たとえば、 `*.warning` と `.warning` は等価です。

## 例

### HTML

```html
<p class="warning">
  <span lang="ja-jp">緑色の span</span> が赤い段落の中にあります。
</p>
<p id="maincontent" lang="ja-br">
  <span class="warning">赤い span</span> が緑色の段落の中にあります。
</p>
```

### CSS

```css
* [lang^="ja"] {
  color: green;
}

*.warning {
  color: red;
}

*#maincontent {
  border: 1px solid blue;
}

.floating {
  float: left;
}

/* 浮動要素の次の兄弟要素の回り込みを自動的に解除する */
.floating + * {
  clear: left;
}
```

### 結果

{{EmbedLiveSample('Examples')}}

### 名前空間

この例では、セレクターは example 名前空間内の要素にのみ一致します。

```css
@namespace example url("http://www.example.com/");
example|* {
  color: blue;
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [CSS セレクター](/ja/docs/Web/CSS/Guides/Selectors)
- [CSS の学習: セレクター](/ja/docs/Learn_web_development/Core/Styling_basics/Basic_selectors)

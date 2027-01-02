---
title: 要素型セレクター
slug: Web/CSS/Reference/Selectors/Type_selectors
l10n:
  sourceCommit: 7484d45816002fbf082a59c5d95c38a1eb2b2e4b
---

CSS の**要素型セレクター** (type selector) は、要素のノード名を基に要素を照合します。つまり、文書内で指定した型の要素をすべて選択します。

```css
/* すべての <a> 要素。 */
a {
  color: red;
}
```

要素型セレクターは {{CSSXref("@namespace")}} を使用して名前空間を付けることができます。これは、複数の名前空間を含む文書、例えば HTML とインライン SVG または MathML、または複数の語彙が混在した XML などを扱うのに有用です。

- `ns|h1` - 名前空間 _ns_ の中で `<h1>` 要素に一致します
- `*|h1` - `<h1>` 要素に一致します
- `|h1` - 名前空間が宣言されていない `<h1>` 要素に一致します

## 構文

```css
要素名 { スタイルプロパティ }
```

## 例

### HTML

```html
<span>テキストを持つ span です。</span>
<p>テキストを持つ p です。</p>
<span>追加のテキストを持つ span です。</span>
```

### CSS

```css
span {
  background-color: skyblue;
}
```

### 結果

{{EmbedLiveSample('Examples', '100%', 150)}}

### 名前空間

この例では、セレクターは example 名前空間内の `<h1>` 要素にのみ一致します。

```css
@namespace example url("http://www.example.com/");
example|h1 {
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

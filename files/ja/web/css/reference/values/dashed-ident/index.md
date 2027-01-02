---
title: "`<dashed-ident>` データ型"
short-title: <dashed-ident>
slug: Web/CSS/Reference/Values/dashed-ident
l10n:
  sourceCommit: 74f6e26e70721281aeb500ba4f8c1f06f20b0100
---

**`<dashed-ident>`** は [CSS](/ja/docs/Web/CSS) の[データ型](/ja/docs/Web/CSS/Reference/Values/Data_types)で、大文字と小文字を区別し、先頭に 2 つのダッシュが付く {{cssxref("custom-ident")}} です。{{glossary("identifier", "識別子")}}として使用される任意の文字列を表します。

## 構文

`<dashed-ident>` の構文は CSS の識別子（プロパティ名など）と似ていますが、大文字と小文字を区別します。これは、2 つのダッシュ (`--`) の後にユーザー定義の識別子を続けたものです。

先頭の二重ダッシュにより、CSS コードブロック内で簡単に識別でき、標準の CSS キーワードとの名前の衝突も避けられます。

{{cssxref("custom-ident")}} と同様に、`<dashed-ident>` はユーザーが定義します。ただし、CSS 言語自体が定義する `<custom-ident>` もあります。`<dashed-ident>` は常にユーザーが定義します。

## 例

### CSS カスタムプロパティでの使用

`<dashed-ident>` を [CSS カスタムプロパティ](/ja/docs/Web/CSS/Guides/Cascading_variables/Using_custom_properties)として使用する場合、まずプロパティを宣言し、その後 [CSS の `var()` 関数](/ja/docs/Web/CSS/Reference/Values/var)内で `<dashed-ident>` を使用します。

```css
html {
  --primary-color: red;
  --secondary-color: blue;
  --tertiary-color: green;
}

h1,
h4 {
  color: var(--primary-color);
}

h2,
h5 {
  color: var(--secondary-color);
}

h3,
h6 {
  color: var(--tertiary-color);
}
```

### @color-profile での使用

`<dashed-ident>` を {{cssxref("@color-profile")}} アットルールで使用する場合、まずアットルールを宣言し、その後 [CSS の `color()` 関数](/ja/docs/Web/CSS/Reference/Values/color_value/color)内で `<dashed-ident>` を使用します。

```css
@color-profile --my-color-profile {
  src: url("https://example.org/SWOP2006_Coated5v2.icc");
}

.header {
  background-color: color(--my-color-profile 0% 70% 20% 0%);
}
```

### @font-palette-values での使用

`<dashed-ident>` を {{cssxref("@font-palette-values")}} アットルールで使用する場合、まずアットルールを宣言し、その後 {{cssxref("font-palette")}} プロパティの値として `<dashed-ident>` を使用します。

```css
@font-palette-values --my-palette {
  font-family: "Bixa";
  base-palette: 1;
  override-colors: 0 red;
}

h1,
h2,
h3,
h4 {
  font-palette: --my-palette;
}
```

### env() と param() での使用

外部リソース内で {{cssxref("env")}} CSS 関数に `<dashed-ident>` を指定すると、その値を {{cssxref("param")}} CSS 関数で更新できます。

```svg
<svg viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
  <path fill="env(--color, black)" d="..." />
</svg>
```

```css
path:hover {
  link-parameters: param(--color, tomato);
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

_この型は実際の型ではなく、他の CSS 構文の定義を簡略化するために使用する便宜的な型であるため、ブラウザーの互換性に関する情報はありません。_

## 関連情報

- {{cssxref("ident")}}
- {{cssxref("custom-ident")}}

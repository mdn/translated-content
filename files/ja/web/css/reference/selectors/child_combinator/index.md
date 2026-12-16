---
title: 子結合子
slug: Web/CSS/Reference/Selectors/Child_combinator
l10n:
  sourceCommit: 7484d45816002fbf082a59c5d95c38a1eb2b2e4b
---

**子結合子** (child combinator) (`>`) は 2 つの CSS セレクターの間に置きます。1 つ目のセレクターに一致する要素の直接の子要素のうち、2 つ目のセレクターに一致するものだけが選択されます。

```css
/* "my-things" クラスを持つリストの子要素であるリスト項目 */
ul.my-things > li {
  margin: 2em;
}
```

2 つ目のセレクターに一致する要素は、1 つ目のセレクターに一致する要素の直接の子要素でなければなりません。これは、[子孫結合子](/ja/docs/Web/CSS/Reference/Selectors/Descendant_combinator)よりも条件が厳密です。子孫結合子は、DOM ツリーをさかのぼる段数にかかわらず、1 つ目のセレクターに一致する要素を祖先に持ち、2 つ目のセレクターに一致するすべての要素に一致します。

## 構文

```css-nolint
/* > 結合子の周辺の空間はオプションですが、推奨されます。 */
セレクター1 > セレクター2 { /* スタイルプロパティ */ }
```

## 例

### HTML

```html
<div>
  <span>
    div 内の span #1。
    <span>div 内の span の中にある span #2。</span>
  </span>
</div>
<span>div の外にある span #3。</span>
```

### CSS

```css
span {
  background-color: aqua;
}

div > span {
  background-color: yellow;
}
```

### 結果

{{EmbedLiveSample("Examples", "100%", 100)}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [子孫結合子](/ja/docs/Web/CSS/Reference/Selectors/Descendant_combinator)

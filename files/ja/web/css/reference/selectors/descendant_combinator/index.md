---
title: 子孫結合子
slug: Web/CSS/Reference/Selectors/Descendant_combinator
l10n:
  sourceCommit: 7484d45816002fbf082a59c5d95c38a1eb2b2e4b
---

**子孫結合子** (descendant combinator) は、通常は単一の空白文字 (" ") で表されます。2 つの CSS セレクターを結合し、2 つ目のセレクターに一致する要素は、1 つ目のセレクターに一致する要素を祖先（親、その親、そのさらに親など）に持つ場合に選択されます。子孫結合子を利用したセレクターは _子孫セレクター_ と呼ばれます。

```css
/* "my-things" リストの子孫のリスト項目 */
ul.my-things li {
  margin: 2em;
}
```

子孫結合子は、技術的には他の結合子がない 2 つのセレクターの間にある 1 つ以上の {{Glossary("CSS")}} の{{Glossary("Whitespace", "ホワイトスペース")}}文字 ― 空白文字や 4 種類の制御文字 (復帰、ページ送り、改行、タブ文字) のうちの 1 つ ― です。さらに、結合子としてのホワイトスペース文字には任意の数の CSS コメントを含めることができます。

## 構文

```css
セレクター1 セレクター2 {
  /* プロパティ宣言 */
}
```

## 例

### HTML

```html
<ul>
  <li>
    <div>アイテム 1</div>
    <ul>
      <li>サブアイテム A</li>
      <li>サブアイテム B</li>
    </ul>
  </li>
  <li>
    <div>アイテム 2</div>
    <ul>
      <li>サブアイテム A</li>
      <li>サブアイテム B</li>
    </ul>
  </li>
</ul>
```

### CSS

```css
li {
  list-style-type: disc;
}

li li {
  list-style-type: circle;
}
```

### 結果

{{EmbedLiveSample("Examples", "100%", 160)}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [子結合子](/ja/docs/Web/CSS/Reference/Selectors/Child_combinator)

---
title: 次兄弟結合子
slug: Web/CSS/Reference/Selectors/Next-sibling_combinator
l10n:
  sourceCommit: 7484d45816002fbf082a59c5d95c38a1eb2b2e4b
---

**次兄弟結合子** (next-sibling combinator, `+`) は 2 つのセレクターを接続し、1 つ目のセレクターに一致する要素の直後に 2 つ目のセレクターに一致する要素があり、両者が同じ親{{DOMxRef("element", "要素")}}の子である場合にのみ一致します。

```css
/* 画像の直後に来る段落 */
img + p {
  font-weight: bold;
}
```

## 構文

```css-nolint
/* 結合子の前後の空白はオプションですが、推奨されます。 */
直前の要素 + 対象の要素 { スタイルプロパティ }
```

## 例

### 基本的な例

この例は、次の兄弟要素が特定の型である場合に選択する方法を示しています。

#### HTML

```html
<ul>
  <li>項目 1</li>
  <li>項目 2！</li>
  <li>項目 3</li>
</ul>
```

#### CSS

同じ種類の中で最初に現れる `<li>` の直後の `<li>` にだけスタイルを設定します。

```css
li:first-of-type + li {
  color: red;
  font-weight: bold;
}
```

#### 結果

{{EmbedLiveSample("Basic usage", "100%", 100)}}

### 直前の兄弟を選択

次兄弟結合子は、直前の兄弟要素を選択するために、{{cssxref(":has()")}} 関数型セレクター内に含めることができます。

#### HTML

```html
<ul>
  <li>項目 1</li>
  <li>項目 2</li>
  <li>項目 3！</li>
  <li>項目 4</li>
</ul>
```

#### CSS

次の兄弟要素が `<li>` で、その種類の中で最後の要素である場合に限り、対象の `<li>` にスタイルを設定します。

```css
li:has(+ li:last-of-type) {
  color: red;
  font-weight: bold;
}
```

#### 結果

{{EmbedLiveSample("Selecting a previous sibling", "100%", 100)}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [後続兄弟結合子](/ja/docs/Web/CSS/Reference/Selectors/Subsequent-sibling_combinator)

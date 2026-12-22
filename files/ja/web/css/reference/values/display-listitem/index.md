---
title: "`<display-listitem>` データ型"
short-title: <display-listitem>
slug: Web/CSS/Reference/Values/display-listitem
l10n:
  sourceCommit: c88e03530319b73272fd4f9a9f6ebe878f026004
---

`list-item` キーワードは、{{CSSxRef("list-style")}} プロパティで指定された内容（例えば箇条書きの記号）を含む `::marker` 擬似要素と、要素自身のコンテンツ用に指定された種類の基本ボックスを生成します。

## 構文

`list-item` 単独の値を指定すると、要素はリスト項目のように動作します。これは {{CSSxRef("list-style-type")}} や {{CSSxRef("list-style-position")}} と共に使用することができます。

`list-item` は {{CSSxRef("&lt;display-outside&gt;")}} キーワードのいずれかと、 {{CSSxRef("&lt;display-inside&gt;")}} の `flow` または `flow-root` キーワードと組み合わせることもできます。

> [!NOTE]
> 2 つの値の構文に対応しているブラウザーでは、内部表示種別がないと既定で `flow` になります。外部表示種別が指定されないと、基本ボックスは外部表示種別が `block` になります。

## 形式文法

{{csssyntax}}

## 例

### HTML

```html
<div class="fake-list">リストアイテムとして表示します</div>
```

### CSS

```css
.fake-list {
  display: list-item;
  list-style-position: inside;
}
```

### 結果

{{EmbedLiveSample("Examples", "100%", 150)}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{CSSxRef("display")}}
  - {{CSSxRef("&lt;display-outside&gt;")}}
  - {{CSSxRef("&lt;display-inside&gt;")}}
  - {{CSSxRef("&lt;display-internal&gt;")}}
  - {{CSSxRef("&lt;display-box&gt;")}}
  - {{CSSxRef("&lt;display-legacy&gt;")}}

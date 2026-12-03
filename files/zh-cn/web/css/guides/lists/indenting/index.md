---
title: 使列表缩进一致
slug: Web/CSS/Guides/Lists/Indenting
l10n:
  sourceCommit: 7cabe7010a0ccfcf587ddac1571963eba102090d
---

最常见的列表样式更改之一是缩进距离的改变，即列表项向右推移的距离。本文将帮助你理解如何缩进列表项，从而使列表项标记保持可见。

要了解为什么会出现这种情况，更重要的是如何完全避免问题，我们有必要研究一下列表构造的细节。

## 创建一个列表

### 独立的列表项

首先，我们来看一个单纯的列表项，它没有嵌套在任何列表中。使用 HTML {{htmlelement("li")}} 元素时，浏览器会将其 {{cssxref("display")}} 值设置为 `list-item`。未嵌套在列表中的列表项是否会带有标记（或称之为“项目符号”）取决于浏览器。我们可以使用 {{cssxref("list-style-type", "list-style-type: none")}} 移除该项目符号。

```css
li {
  border: 1px dashed red;
}
li:nth-of-type(n + 4) {
  list-style-type: none;
}
```

```css hidden
li {
  width: 15em;
}
```

```html hidden
<p>Default bullets depend on the browser:</p>
<li>A list item</li>
<li>A list item</li>
<li>A list item</li>
<p>These list items have their bullets removed:</p>
<li>A list item</li>
<li>A list item</li>
<li>A list item</li>
```

{{EmbedLiveSample("独立的列表项", "100%", 200)}}

红色虚线边框代表每个列表项内容区域的外部边界。此时，列表项没有任何内边距或边框。

### 嵌套的列表项

现在，我们用一个父元素来封装它们；在本例中，我们将用一个无序列表（即 `<ul>`）来封装它们。根据 CSS 盒模型，列表项的盒子必须显示在父元素的内容区域内。

```css live-sample___nested-list-items
ul {
  border: 1px dashed blue;
}
li {
  border: 1px dashed red;
  list-style-type: none;
}
```

```css hidden live-sample___nested-list-items
body {
  width: 15em;
}
```

```html hidden live-sample___nested-list-items
<ul>
  <li>A list item</li>
  <li>A list item</li>
  <li>A list item</li>
</ul>
```

{{EmbedLiveSample("nested-list-items", "100%", 150)}}

蓝色虚线边框向我们显示了 `<ul>` 元素内容区域的边缘。该父元素同时带有外边距和内边距。浏览器会为无序列表设置以下默认样式：

```css
ul {
  /* user-agent styles */
  display: block;
  list-style-type: disc;
  margin-block-start: 1em;
  margin-block-end: 1em;
  padding-inline-start: 40px;
}
```

### 默认的项目符号位置

现在我们把列表项标记加回来。由于这是一个无序列表，列表项会从其父元素 `<ul>` 继承浏览器样式 `list-style-type: disc;`，即实心圆“项目符号”。

```css
li {
  border: 1px dashed red;
}
ul {
  border: 1px dotted blue;
}
ul:last-of-type {
  list-style-position: inside;
}
```

```css hidden
ul {
  width: 15em;
}
```

```html hidden
<p>These default to <code>list-style-position: outside</code>.</p>
<ul>
  <li>A list item</li>
  <li>A list item</li>
  <li>A list item</li>
</ul>
<p>These have <code>list-style-position: inside</code> set.</p>
<ul>
  <li>A list item</li>
  <li>A list item</li>
  <li>A list item</li>
</ul>
```

{{EmbedLiveSample("默认的项目符号位置", "100%", 220)}}

从外观上看，标记位于 `<ul>` 内容区域*之外*，但这并不是最重要的部分。关键在于标记被放置在 `<li>` 元素而不是 `<ul>` 元素的“主盒子”之外。它们有点像列表项的附属物，悬挂在 `<li>` 内容区域之外，但仍与 `<li>` 相连。

这就是为什么在每一个现代浏览器中，当 {{cssxref("list-style-position")}} 的值默认为或被显式设置为 `outside` 时，标记都会被置于为 `<li>` 元素设置的任何边框之外。当我们将其改为 `inside` 时，标记就会出现在 `<li>` 的内容中，就像放在 `<li>` 最开头的行内框一样。

## 默认缩进

如上所述，所有浏览器都会为父元素 `<ul>` 提供外边距和内边距。尽管各用户代理的 CSS 略有不同，但它们都包含以下样式：

```css
ul,
ol {
  /* user-agent styles */
  display: block;
  list-style-type: disc;
  margin-block-start: 1em;
  margin-block-end: 1em;
  padding-inline-start: 40px;
}
ol {
  list-style-type: decimal;
}
li {
  display: list-item;
  text-align: match-parent;
}
::marker {
  unicode-bidi: isolate;
  font-variant-numeric: tabular-nums;
  text-transform: none;
}
```

所有浏览器默认都会将 `<ul>` 元素的 {{cssxref("padding-inline-start")}} 设置为 40 像素。在从左到右书写的语言（如英语）中，这就是左*内边距*。在作者样式表（也就是你的样式表）中设置的任何内边距都会优先生效。

如果你想明确指定，可以在样式表中进行如下设置，以确保文档主要内容区域（即 {{htmlelement("main")}} 部分）中的列表项能够正确缩进（除非另有覆盖）：

```css
:where(main ol, main ul) {
  margin-inline-start: 0;
  padding-inline-start: 40px;
}
```

并且，始终将 `<li>` 元素嵌套在 `<ul>` 或 `<ol>` 中。

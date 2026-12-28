---
title: Element：currentCSSZoom 属性
short-title: currentCSSZoom
slug: Web/API/Element/currentCSSZoom
l10n:
  sourceCommit: 05d163d91bc362d9fac905c63565c7741525c7fb
---

{{APIRef("DOM")}}

{{domxref("Element")}} 接口的 **`currentCSSZoom`** 只读属性返回元素的实际 CSS 缩放倍数。

计算时，浏览器会将元素自身及其所有祖先元素的 [CSS `zoom`](/zh-CN/docs/Web/CSS/Reference/Properties/zoom) 值相乘。例如，若三个嵌套元素的 `zoom` 值从外到内分别为 2、1.5 和 3，则最内层元素的 `currentCSSZoom` 值为 9（2 × 1.5 × 3）。

如果元素没有对应的 CSS 盒子（例如，元素本身或其任一祖先元素设置了 `display: none`），则 `currentCSSZoom` 的值为 1。

{{domxref("Element.getBoundingClientRect()")}} 等方法返回元素的大小及其相对于视口的位置。这些值已计入 CSS `zoom` 的影响。

`client*` 属性（如 {{domxref("Element.clientHeight")}}）和 `offset*` 属性（如 {{domxref("HTMLElement.offsetHeight")}}）的值则以元素自身为参照，未计入缩放。传给 {{domxref("Element.scroll()")}} 等 `scroll*()` 方法的滚动坐标也是如此。

将这些值乘以 `currentCSSZoom` 即可得到缩放后的值。

## 值

一个数值，表示元素的实际 CSS 缩放倍数。如果元素未渲染，则返回 1。

## 示例

在此示例中，我们用一组嵌套的 `<div>` 元素来演示 `currentCSSZoom` 的计算方式。

最外层的 `parent` 未设置 `zoom`。它的子元素 `child1` 设置了 `zoom: 2`，而嵌套在 `child1` 中的 `child2` 设置了 `zoom: 3`。`child2` 的两个子元素都未设置 `zoom`，其中一个通过 `display: none` 隐藏。

```html
<div id="parent">
  parent
  <div style="zoom: 2" id="child1">
    child1 (zoom: 2)
    <div style="zoom: 3" id="child2">
      child2 (zoom: 3)
      <div id="child3-rendered">child3-rendered</div>
      <div style="display: none" id="child3-not-rendered">
        child3-not-rendered
      </div>
    </div>
  </div>
</div>
```

```html hidden
<pre id="log"></pre>
```

```css hidden
#log {
  height: 95px;
  overflow: scroll;
  margin: 10px;
  border: 1px solid black;
}
```

```js hidden
const logElement = document.querySelector("#log");
function log(text) {
  logElement.innerText = `${logElement.innerText}${text}\n`;
  logElement.scrollTop = logElement.scrollHeight;
}
```

以下 JavaScript 代码将各层元素的 `zoom` 设置和 `currentCSSZoom` 值输出到日志中。

```js
if ("currentCSSZoom" in Element.prototype) {
  const parent = document.querySelector("#parent");
  log(`parent（未设置 zoom）的 currentCSSZoom 为 ${parent.currentCSSZoom}`);
  const child1 = document.querySelector("#child1");
  log(`child1（zoom: 2）的 currentCSSZoom 为 ${child1.currentCSSZoom}`);
  const child2 = document.querySelector("#child2");
  log(`child2（zoom: 3）的 currentCSSZoom 为 ${child2.currentCSSZoom}`);
  const child3Rendered = document.querySelector("#child3-rendered");
  log(
    `child3-rendered（未设置 zoom）的 currentCSSZoom 为 ${child3Rendered.currentCSSZoom}`,
  );
  const child3NotRendered = document.querySelector("#child3-not-rendered");
  log(
    `child3-not-rendered（未渲染）的 currentCSSZoom 为 ${child3NotRendered.currentCSSZoom}`,
  );
} else {
  log("此浏览器不支持 Element.currentCSSZoom");
}
```

`parent` 的 `zoom` 值默认为 1。渲染时，`child1` 的文本大小是 `parent` 的 2 倍。由于 `child2` 嵌套在 `child1` 中，它的文本大小是 `parent` 的 6 倍（2 × 3）。在下方的日志中，这三个元素的 `currentCSSZoom` 值依次为 1、2 和 6。

`child3-rendered` 没有设置 `zoom`，但它的 `currentCSSZoom` 值与 `child2` 相同，也是 6。`child3-not-rendered` 未渲染，因此其 `currentCSSZoom` 值为 1。

{{EmbedLiveSample("示例", "100%", "400px")}}

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 参见

- [CSS `zoom`](/zh-CN/docs/Web/CSS/Reference/Properties/zoom)

---
title: Element：scrollsnapchange 事件
short-title: scrollsnapchange
slug: Web/API/Element/scrollsnapchange_event
l10n:
  sourceCommit: 195b87dbb0e63aab27700b606fc96c4cd7982f64
---

{{APIRef}}{{SeeCompatTable}}

当新的吸附目标被选中时，{{domxref("Element")}} 接口的 **`scrollsnapchange`** 事件会在滚动操作结束时于[滚动容器](/zh-CN/docs/Glossary/Scroll_container)上触发，触发时机就在对应的 {{domxref("Element/scrollend_event", "scrollend")}} 事件之前。

当用户在滚动容器内完成滚动——例如使用触摸手势，或在滚动条上拖动鼠标指针——并松开手势时，滚动操作结束。

## 语法

在 {{domxref("EventTarget/addEventListener", "addEventListener()")}} 方法中使用事件名称：

```js-nolint
addEventListener("scrollsnapchange", (event) => { })
```

或者，赋值给接口的[事件处理器属性](/zh-CN/docs/Web/API/Document_Object_Model/Events#使用_onevent_属性)：

```js-nolint
onscrollsnapchange = (event) => { }
```

## 事件类型

一个 {{domxref("SnapEvent")}}，其继承自通用的 {{domxref("Event")}} 类型。

## 示例

### 基本用法

假设我们有一个包含大量内容、因而会产生滚动的 {{htmlelement("main")}} 元素：

```html
<main>
  <!-- 大量内容 -->
</main>
```

结合使用 CSS 的 {{cssxref("scroll-snap-type")}} 属性和其他属性，即可将 `<main>` 元素变成滚动容器，使其在滚动时吸附到自己的子元素。例如：

```css
main {
  width: 250px;
  height: 450px;
  overflow: scroll;
  scroll-snap-type: block mandatory;
}
```

下面的 JavaScript 代码片段会在 `<main>` 元素的某个子元素成为新选中的吸附目标时，在该元素上触发 `scrollsnapchange` 事件。在处理函数中，我们在 {{domxref("SnapEvent.snapTargetBlock")}} 属性所引用的子元素上设置 `selected` 类，事件触发时可以用它为这个元素设置样式，使其看起来像被选中了（例如配上动画）。

```js
const scrollingElem = document.querySelector("main");

scrollingElem.addEventListener("scrollsnapchange", (event) => {
  event.snapTargetBlock.classList.add("selected");
});
```

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 参见

- {{domxref("Element/scrollsnapchanging_event", "scrollsnapchanging")}} 事件
- {{DOMxRef("Document/scrollend_event", "scrollend")}} 事件
- {{domxref("SnapEvent")}}
- CSS 的 {{cssxref("scroll-snap-type")}} 属性
- [CSS 滚动吸附](/zh-CN/docs/Web/CSS/Guides/Scroll_snap)模块
- [使用滚动吸附事件](/zh-CN/docs/Web/CSS/Guides/Scroll_snap/Using_scroll_snap_events)
- developer.chrome.com 上的 [Scroll Snap Events](https://developer.chrome.google.cn/blog/scroll-snap-events)（2024）

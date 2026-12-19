---
title: Element：ariaOrientation 属性
short-title: ariaOrientation
slug: Web/API/Element/ariaOrientation
l10n:
  sourceCommit: f65f7f6e4fda2cb1bd0e7db17777e2cb20be7d27
---

{{APIRef("DOM")}}

{{domxref("Element")}} 接口的 **`ariaOrientation`** 属性反映了 [`aria-orientation`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-orientation) 属性的值，该属性指示元素的方向是水平、垂直，还是未知/不明确。

## 值

一个字符串，取值如下：

- `"horizontal"`
  - : 元素是水平的。
- `"vertical"`
  - : 元素是垂直的。
- `"undefined"`
  - : 元素的方向未知。

## 示例

在此示例中，ID 为 `handle_zoomSlider` 的元素的 [`aria-orientation`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-orientation) 属性值设置为 `"vertical"`。我们通过 `ariaOrientation` 将其更新为 `"horizontal"`。

```html
<div
  id="handle_zoomSlider"
  role="slider"
  aria-orientation="vertical"
  aria-valuemin="0"
  aria-valuemax="17"
  aria-valuenow="14"
  tabindex="0">
  <span>11</span>
</div>
```

```js
let el = document.getElementById("handle_zoomSlider");
console.log(el.ariaOrientation); // "vertical"
el.ariaOrientation = "horizontal";
console.log(el.ariaOrientation); // "horizontal"
```

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

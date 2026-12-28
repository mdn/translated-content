---
title: Element：ariaValueMax 属性
short-title: ariaValueMax
slug: Web/API/Element/ariaValueMax
l10n:
  sourceCommit: f65f7f6e4fda2cb1bd0e7db17777e2cb20be7d27
---

{{APIRef("DOM")}}

{{domxref("Element")}} 接口的 **`ariaValueMax`** 属性反映了 [`aria-valuemax`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-valuemax) 属性的值。该属性定义了范围微件允许的最大值。

## 值

一个包含数字的字符串。

## 示例

在此示例中，ID 为 `slider` 的元素的 [`aria-valuemax`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-valuemax) 属性设置为 `"7"`。我们通过 `ariaValueMax` 将其值更新为 `"6"`。

```html
<div
  id="slider"
  role="slider"
  aria-valuenow="1"
  aria-valuemin="1"
  aria-valuemax="7"
  aria-valuetext="星期日"></div>
```

```js
let el = document.getElementById("slider");
console.log(el.ariaValueMax); // 7
el.ariaValueMax = "6";
console.log(el.ariaValueMax); // 6
```

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

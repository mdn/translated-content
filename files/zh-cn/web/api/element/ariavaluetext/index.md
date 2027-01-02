---
title: Element：ariaValueText 属性
short-title: ariaValueText
slug: Web/API/Element/ariaValueText
l10n:
  sourceCommit: f65f7f6e4fda2cb1bd0e7db17777e2cb20be7d27
---

{{APIRef("DOM")}}

{{domxref("Element")}} 接口的 **`ariaValueText`** 属性反映了 [`aria-valuetext`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-valuetext) 属性的值，该属性定义了范围微件的 aria-valuenow 的人类可读文本替代。

## 值

一个字符串。

## 示例

在此示例中，ID 为 `slider` 的元素的 `aria-valuetext` 属性设置为 `"星期日"`，为范围控件提供人类可读的值。我们通过 `ariaValueText` 将它的值更新为 `"星期一"`。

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
console.log(el.ariaValueText); // 星期日
el.ariaValueText = "星期一";
console.log(el.ariaValueText); // 星期一
```

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

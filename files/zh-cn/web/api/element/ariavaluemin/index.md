---
title: Element：ariaValueMin 属性
short-title: ariaValueMin
slug: Web/API/Element/ariaValueMin
l10n:
  sourceCommit: f65f7f6e4fda2cb1bd0e7db17777e2cb20be7d27
---

{{APIRef("DOM")}}

{{domxref("Element")}} 接口的 **`ariaValueMin`** 属性反映了 [`aria-valuemin`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-valuemin) 属性的值。该属性定义了范围微件允许的最小值。

## 值

一个包含数字的字符串。

## 示例

在此示例中，ID 为 `slider` 的元素的 `aria-valuemin` 属性设置为 `"1"`。我们通过 `ariaValueMin` 将其值更新为 `"2"`。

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
console.log(el.ariaValueMin); // 1
el.ariaValueMin = "2";
console.log(el.ariaValueMin); // 2
```

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

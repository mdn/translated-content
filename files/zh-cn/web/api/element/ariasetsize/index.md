---
title: Element：ariaSetSize 属性
short-title: ariaSetSize
slug: Web/API/Element/ariaSetSize
l10n:
  sourceCommit: f65f7f6e4fda2cb1bd0e7db17777e2cb20be7d27
---

{{APIRef("DOM")}}

{{domxref("Element")}} 接口的 **`ariaSetSize`** 属性反映了 [`aria-setsize`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-setsize) 属性的值。该属性定义了当前列表项集合或树项集合中的项数。

## 值

一个包含整数的字符串。

## 示例

在此示例中，ID 为 `tab-id` 的元素的 `aria-setsize` 属性设置为 `"3"`，以告知设备该组中当前有 3 个选项卡。我们通过 `ariaSetSize` 将其值更新为 `"4"`。

```html
<button
  role="tab"
  aria-selected="true"
  aria-setsize="3"
  aria-controls="tabpanel-id"
  id="tab-id">
  选项卡标签
</button>
```

```js
let el = document.getElementById("tab-id");
console.log(el.ariaSetSize); // 3
el.ariaSetSize = "4";
console.log(el.ariaSetSize); // 4
```

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 参见

- [ARIA：tab 角色](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/tab_role)

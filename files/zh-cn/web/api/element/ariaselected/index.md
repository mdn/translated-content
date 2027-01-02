---
title: Element：ariaSelected 属性
short-title: ariaSelected
slug: Web/API/Element/ariaSelected
l10n:
  sourceCommit: f65f7f6e4fda2cb1bd0e7db17777e2cb20be7d27
---

{{APIRef("DOM")}}

{{domxref("Element")}} 接口的 **`ariaSelected`** 属性反映了 [`aria-selected`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-selected) 属性的值。对于具有选中状态的元素，该值表示元素当前的“选中”状态。

## 值

一个字符串，取值如下：

- `"true"`
  - : 该项已选中。
- `"false"`
  - : 该项未选中。
- `"undefined"`
  - : 该项不可选。

## 示例

在此示例中，ID 为 `tab-id` 的元素的 `aria-selected` 属性值设置为 `"true"`。我们通过 `ariaSelected` 将其更新为 `"false"`。

```html
<button role="tab" aria-selected="true" aria-controls="tabpanel-id" id="tab-id">
  选项卡标签
</button>
```

```js
let el = document.getElementById("tab-id");
console.log(el.ariaSelected); // true
el.ariaSelected = "false";
console.log(el.ariaSelected); // false
```

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 参见

- [ARIA：tab 角色](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/tab_role)

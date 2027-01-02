---
title: Element：ariaMultiSelectable 属性
short-title: ariaMultiSelectable
slug: Web/API/Element/ariaMultiSelectable
l10n:
  sourceCommit: ce12c10364f35c64184dec44be85537b7e10d91f
---

{{APIRef("DOM")}}

{{domxref("Element")}} 接口的 **`ariaMultiSelectable`** 属性反映了 [`aria-multiselectable`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-multiselectable) 属性的值。该值表示用户是否可以在当前可选的后代元素中同时选中多项。

> [!NOTE]
> 请尽可能使用 HTML {{htmlelement("select")}} 元素，因为它具有内置语义，无需使用 ARIA 属性。

## 值

一个字符串，取值如下：

- `"true"`
  - : 可以同时选中多项。
- `"false"`
  - : 只能选中一项。

## 示例

在此示例中，ID 为 `listbox1` 的元素的 `aria-multiselectable` 属性设置为 `"true"`，表示该列表框允许多选。我们通过 `ariaMultiSelectable` 将其值更新为 `"false"`。

```html
<div
  role="listbox"
  tabindex="0"
  id="listbox1"
  aria-multiselectable="true"
  aria-labelledby="listbox1label"
  aria-activedescendant="listbox1-1">
  <div role="option" id="listbox1-1" class="selected" aria-selected="true">
    绿色
  </div>
  <div role="option" id="listbox1-2">橙色</div>
  <div role="option" id="listbox1-3">红色</div>
</div>
```

```js
let el = document.getElementById("listbox1");
console.log(el.ariaMultiSelectable); // "true"
el.ariaMultiSelectable = "false";
console.log(el.ariaMultiSelectable); // "false"
```

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 参见

- [ARIA：listbox 角色](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/listbox_role)

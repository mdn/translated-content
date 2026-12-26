---
title: Element：ariaRowSpan 属性
short-title: ariaRowSpan
slug: Web/API/Element/ariaRowSpan
l10n:
  sourceCommit: 0b5859108411e47d228a4bb9f30a5556ab17f63c
---

{{APIRef("DOM")}}

{{domxref("Element")}} 接口的 **`ariaRowSpan`** 属性反映了 [`aria-rowspan`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-rowspan) 属性的值。该属性定义了表格、网格或树形网格中单元格或网格单元格所跨的行数。

## 值

一个包含整数的字符串。

## 示例

在此示例中，ID 为 `spanning-heading` 的元素的 `aria-rowspan` 属性设置为 `"3"`。我们通过 `ariaRowSpan` 将其值更新为 `"2"`。

```html
<table>
  <thead>
    <tr>
      <th id="spanning-heading" rowspan="3" aria-rowspan="3">跨行表头</th>
      <th>表头</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>一</td>
    </tr>
    <tr>
      <td>二</td>
    </tr>
  </tbody>
</table>
```

```js
let el = document.getElementById("spanning-heading");
console.log(el.ariaRowSpan);
el.ariaRowSpan = "2";
console.log(el.ariaRowSpan);
```

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 参见

- [ARIA：table 角色](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/table_role)

---
title: Element：ariaModal 属性
short-title: ariaModal
slug: Web/API/Element/ariaModal
l10n:
  sourceCommit: f65f7f6e4fda2cb1bd0e7db17777e2cb20be7d27
---

{{APIRef("DOM")}}

{{domxref("Element")}} 接口的 **`ariaModal`** 属性反映了 `aria-modal` 属性的值，该属性指示元素是否以模态方式显示。对于设置了 `role="dialog"` 的元素，可以使用 `aria-modal` 告知辅助技术对话框外的内容不可交互，无需再为背景内容设置 `aria-hidden`。

## 值

具有以下值之一的字符串：

- `"true"`
  - : 元素以模态方式显示。
- `"false"`
  - : 元素以非模态方式显示。

## 示例

在此示例中，ID 为 `address-modal` 的元素上的 `aria-modal` 属性被设置为 `"true"`，表示这是一个模态对话框。通过 `ariaModal`，我们将其值更新为 `"false"`。

```html
<div
  role="dialog"
  id="address-modal"
  aria-labelledby="dialog1Title"
  aria-describedby="dialog1Desc"
  aria-modal="true"></div>
```

```js
let el = document.getElementById("address-modal");
console.log(el.ariaModal); // "true"
el.ariaModal = "false";
console.log(el.ariaModal); // "false"
```

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 参见

- [ARIA：dialog 角色](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/dialog_role)

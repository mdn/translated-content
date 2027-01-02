---
title: Element：ariaPressed 属性
short-title: ariaPressed
slug: Web/API/Element/ariaPressed
l10n:
  sourceCommit: ce12c10364f35c64184dec44be85537b7e10d91f
---

{{APIRef("DOM")}}

{{domxref("Element")}} 接口的 **`ariaPressed`** 属性反映了 [`aria-pressed`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-pressed) 属性的值。该值表示切换按钮当前的“按下”状态。

> [!NOTE]
> 请尽可能使用 `type="button"` 的 HTML {{htmlelement("input")}} 元素或 {{htmlelement("button")}} 元素，因为这些元素具有内置语义，无需使用 ARIA 属性。

## 值

一个字符串，取值如下：

- `"true"`
  - : 该元素处于按下状态。
- `"false"`
  - : 该元素支持按下状态，但当前未按下。
- `"mixed"`
  - : 表示三态切换按钮处于混合状态。
- `"undefined"`
  - : 该元素不支持按下状态。

## 示例

在此示例中，ID 为 `saveChanges` 的元素的 `aria-pressed` 属性设置为 `"false"`，表示该按钮当前未按下。我们通过 `ariaPressed` 将其值更新为 `"true"`。

```html
<div id="saveChanges" tabindex="0" role="button" aria-pressed="false">保存</div>
```

```js
let el = document.getElementById("saveChanges");
console.log(el.ariaPressed); // "false"
el.ariaPressed = "true";
console.log(el.ariaPressed); // "true"
```

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 参见

- [ARIA：button 角色](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/button_role)

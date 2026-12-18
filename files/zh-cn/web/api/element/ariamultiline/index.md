---
title: Element：ariaMultiLine 属性
short-title: ariaMultiLine
slug: Web/API/Element/ariaMultiLine
l10n:
  sourceCommit: ce12c10364f35c64184dec44be85537b7e10d91f
---

{{APIRef("DOM")}}

{{domxref("Element")}} 接口的 **`ariaMultiLine`** 属性反映了 [`aria-multiline`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-multiline) 属性的值，该属性指示文本框支持多行输入还是仅支持单行输入。

> [!NOTE]
> 应尽可能使用 `type="text"` 的 HTML {{htmlelement("input")}} 元素或 {{htmlelement("textarea")}} 元素，因为它们内置了相应的语义，无需使用 ARIA 属性。

## 值

具有以下值之一的字符串：

- `"true"`
  - : 这是一个多行文本框。
- `"false"`
  - : 这是一个单行文本框。

## 示例

在此示例中，ID 为 `txtBoxInput` 的文本框用于输入文章的标签。`aria-multiline` 属性设为 `"true"`，表示该文本框支持多行输入。我们通过 `ariaMultiLine` 将其值更新为 `"false"`，表示该文本框仅支持单行输入。

```html
<div id="txtboxMultilineLabel">输入文章的标签</div>
<div
  role="textbox"
  id="txtBoxInput"
  contenteditable="true"
  aria-multiline="true"
  aria-labelledby="txtboxMultilineLabel"
  aria-required="true"></div>
```

```js
let el = document.getElementById("txtBoxInput");
console.log(el.ariaMultiLine); // "true"
el.ariaMultiLine = "false";
console.log(el.ariaMultiLine); // "false"
```

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 参见

- [ARIA：textbox 角色](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/textbox_role)

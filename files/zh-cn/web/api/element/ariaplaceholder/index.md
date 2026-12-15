---
title: Element：ariaPlaceholder 属性
short-title: ariaPlaceholder
slug: Web/API/Element/ariaPlaceholder
l10n:
  sourceCommit: ce12c10364f35c64184dec44be85537b7e10d91f
---

{{APIRef("DOM")}}

{{domxref("Element")}} 接口的 **`ariaPlaceholder`** 属性反映了 `aria-placeholder` 属性的值。该属性定义了一条简短的提示，在控件为空时帮助用户输入数据。

> [!NOTE]
> 应尽可能使用 `type="text"` 的 HTML {{htmlelement("input")}} 元素或 {{htmlelement("textarea")}} 元素，因为它们内置了相应的语义，无需使用 ARIA 属性。

## 值

一个字符串。

## 示例

在此示例中，ID 为 `txtBoxInput` 的文本框用于输入邮政编码。它的 `aria-placeholder` 属性最初设为 `"5 位邮政编码"`。我们通过 `ariaPlaceholder` 将提示改为 `"12345"`，以示例说明输入格式。

```html
<div id="txtboxLabel">请输入你的 5 位邮政编码</div>
<div
  role="textbox"
  id="txtBoxInput"
  contenteditable="true"
  aria-placeholder="5 位邮政编码"
  aria-labelledby="txtboxLabel"></div>
```

```js
let el = document.getElementById("txtBoxInput");
console.log(el.ariaPlaceholder); // "5 位邮政编码"
el.ariaPlaceholder = "12345";
console.log(el.ariaPlaceholder); // "12345"
```

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 参见

- [ARIA：textbox 角色](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/textbox_role)

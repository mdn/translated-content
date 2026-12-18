---
title: Element：ariaInvalid 属性
short-title: ariaInvalid
slug: Web/API/Element/ariaInvalid
l10n:
  sourceCommit: 4578af853ec3e520f4f2038c028c265591cbaa70
---

{{APIRef("DOM")}}

{{domxref("Element")}} 接口的 **`ariaInvalid`** 属性反映了 [`aria-invalid`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-invalid) 属性的值。该属性向无障碍 API 指示输入值是否违反了应用程序的格式要求，适用于以下角色：[`application`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/application_role)、[`checkbox`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/checkbox_role)、[`combobox`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/combobox_role)、[`gridcell`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/gridcell_role)、[`listbox`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/listbox_role)、[`radiogroup`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/radiogroup_role)、[`slider`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/slider_role)、[`spinbutton`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/spinbutton_role)、[`textbox`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/textbox_role) 和 [`tree`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Roles/tree_role)。

如果未设置 `aria-invalid` 属性，或将其设为空字符串，辅助技术会将其视为 `false`。如果该属性的值不是 `false`、`grammar`、`spelling` 或空字符串（`""`），辅助技术会将其视为 `true`。`ariaInvalid` 反映的是 `aria-invalid` 属性的实际值，而非辅助技术对该值的解读。

## 值

具有以下值之一的字符串：

- `"true"`
  - : 元素处于无效状态。
- `"false"`（默认值）
  - : 元素未标记为无效。
- `"grammar"`
  - : 检测到语法错误，元素处于无效状态。
- `"spelling"`
  - : 检测到拼写错误，元素处于无效状态。

## 示例

在此示例中，ID 为 `quote` 的元素没有设置 [`aria-invalid`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-invalid) 属性，因此读取 `ariaInvalid` 会返回 `null`，而辅助技术将该状态视为 `false`。文本 `you are your best thing..` 中有两处错误，句首的 `y` 应大写，句末多了一个句点。因此，我们通过 `ariaInvalid` 将其值更新为 `"grammar"`。

```html
<div id="quote" role="textbox" contenteditable>you are your best thing..</div>
```

```html hidden
<hr />
<pre id="log"></pre>
```

```js hidden
const logElement = document.querySelector("#log");
function log(text) {
  logElement.innerText = `${logElement.innerText}${text}\n`;
  logElement.scrollTop = logElement.scrollHeight;
}
```

```js
const el = document.getElementById("quote");
log(`初始值：${el.ariaInvalid}`);
el.ariaInvalid = "grammar";
log(`更新后的值：${el.ariaInvalid}`);
```

{{EmbedLiveSample("示例", "", "100")}}

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 参见

- {{domxref("Element.ariaRequired")}}
- [`aria-required`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-required)
- [`aria-errormessage`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-errormessage)
- {{domxref("Element.ariaErrorMessageElements")}}

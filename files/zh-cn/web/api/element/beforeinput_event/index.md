---
title: Element：beforeinput 事件
slug: Web/API/Element/beforeinput_event
---

{{APIRef}}

DOM 事件 **`beforeinput`** 在 {{HTMLElement("input")}} 或 {{HTMLElement("textarea")}} 的值即将被修改前触发。与 {{domxref("Element/input_event", "input")}} 事件不同，更改 {{HTMLElement("select")}} 的选项时不会触发 `beforeinput`。这个事件也可以在 {{domxref("HTMLElement.contentEditable", "contenteditable")}} 被设置为 `true` 的元素和打开 {{domxref("Document.designMode", "designMode")}} 后的任何元素上被触发。

In the case of `contenteditable` and `designMode`, the event target is the **editing host**. If these properties apply to multiple elements, the editing host is the nearest ancestor element whose parent isn't editable.

> [!NOTE]
> 用户编辑内容时不一定会触发 `beforeinput`，即使触发，也不一定能取消。例如，输入法组合文本、自动填充或拼写纠正的行为可能因浏览器和操作系统而异。处理 `beforeinput` 时，可通过 {{domxref("Event.cancelable", "event.cancelable")}} 判断能否阻止本次编辑。对于未能拦截的更改，可以在 `input` 事件中检查并按需还原。

<table class="properties">
  <tbody>
    <tr>
      <th>Bubbles</th>
      <td>Yes</td>
    </tr>
    <tr>
      <th>Cancelable</th>
      <td>取决于输入类型和浏览器行为</td>
    </tr>
    <tr>
      <th>Interface</th>
      <td>{{DOMxRef("InputEvent")}}</td>
    </tr>
    <tr>
      <th>Event handler property</th>
      <td><code>onbeforeinput</code></td>
    </tr>
    <tr>
      <th>Sync / Async</th>
      <td>Sync</td>
    </tr>
    <tr>
      <th>Composed</th>
      <td>Yes</td>
    </tr>
    <tr>
      <th>Default Action</th>
      <td>Update the DOM element</td>
    </tr>
  </tbody>
</table>

## 示例

这个例子会在 {{HtmlElement("input")}} 元素的值即将被新的值更新前记录下当前的值。

### HTML

```html
<input placeholder="Enter some text" name="name" />
<p id="values"></p>
```

### JavaScript

```js
const input = document.querySelector("input");
const log = document.getElementById("values");

input.addEventListener("beforeinput", updateValue);

function updateValue(e) {
  log.textContent = e.target.value;
}
```

### 结果

{{EmbedLiveSample("示例")}}

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 参见

- 相关事件：{{domxref("Element/input_event", "input")}}

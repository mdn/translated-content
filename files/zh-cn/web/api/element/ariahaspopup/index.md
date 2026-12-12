---
title: Element：ariaHasPopup 属性
short-title: ariaHasPopup
slug: Web/API/Element/ariaHasPopup
l10n:
  sourceCommit: f65f7f6e4fda2cb1bd0e7db17777e2cb20be7d27
---

{{APIRef("DOM")}}

{{domxref("Element")}} 接口的 **`ariaHasPopup`** 属性反映了 [`aria-haspopup`](/zh-CN/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-haspopup) 属性的值，该属性指示可由元素触发的交互式弹出元素（例如菜单或对话框）的可用性及其类型。

## 值

具有以下值之一的字符串：

- `"false"`
  - : 该元素没有弹出框。
- `"true"`
  - : 该元素具有一个弹出框，且该弹出框是菜单。
- `"menu"`
  - : 该元素具有一个弹出框，且该弹出框是菜单。
- `"listbox"`
  - : 该元素具有一个弹出框，且该弹出框是列表框。
- `"tree"`
  - : 该元素具有一个弹出框，且该弹出框是树。
- `"grid"`
  - : 该元素具有一个弹出框，且该弹出框是网格。
- `"dialog"`
  - : 该元素具有一个弹出框，且该弹出框是对话框。

> [!WARNING]
> 请注意，对不同 `aria-haspopup` 值的支持可能因设置该属性的元素而异。使用 `aria-haspopup` 时，请确保符合 ARIA 规范，并在必要的浏览器和辅助技术中测试，以确认其行为符合预期。

## 示例

在此示例中，ID 为 `animal` 的元素上的 `aria-haspopup` 属性被设置为 `"true"`。通过 `ariaHasPopup`，我们将它的值更新为 `"listbox"`，这是调用 `listbox` 弹出框的组合框的预期值。

```html
<div class="animals-combobox">
  <label for="animal">动物</label>
  <input
    id="animal"
    type="text"
    role="combobox"
    aria-autocomplete="list"
    aria-controls="animals-listbox"
    aria-activedescendant=""
    aria-expanded="false"
    aria-haspopup="true" />
  <ul id="animals-listbox" role="listbox" aria-label="动物">
    <li id="animal-cat" role="option">猫</li>
    <li id="animal-dog" role="option">狗</li>
  </ul>
</div>
```

```js
let el = document.getElementById("animal");
console.log(el.ariaHasPopup); // true
el.ariaHasPopup = "listbox";
console.log(el.ariaHasPopup); // listbox
```

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

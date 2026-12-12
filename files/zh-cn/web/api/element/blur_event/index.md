---
title: blur (event)
slug: Web/API/Element/blur_event
---

{{APIRef}}

当一个元素失去焦点的时候 blur 事件被触发。它和 [`focusout`](/zh-CN/docs/Web/API/Element/focusout_event) 事件的主要区别是 focusout 支持冒泡。

移除当前获得焦点的元素会使其失去焦点。在 Chrome 中，这会在被移除的元素上触发 `blur` 事件。在 Firefox 中，此时不会触发 `blur` 事件。

## 常规信息

- 规范
  - : [DOM L3](https://www.w3.org/TR/DOM-Level-3-Events/#event-type-blur)
- 接口
  - : {{domxref("FocusEvent")}}
- 是否冒泡
  - : 否
- 可取消默认行为
  - : 否
- 目标对象
  - : 元素（Element）
- 默认行为
  - : 无

> [!NOTE]
> {{domxref("Document.activeElement")}} 的值随浏览器的不同而不同（[Firefox bug 452307](https://bugzil.la/452307)）：IE10 把值设为焦点将要移向的对象，而 Firefox 和 Chrome 往往把值设为 `body`。

## 属性

| 属性                               | 类型                       | 描述                              |
| ---------------------------------- | -------------------------- | --------------------------------- |
| `target` {{readonlyInline}}        | {{domxref("EventTarget")}} | 失去焦点的元素。                  |
| `type` {{readonlyInline}}          | {{jsxref("String")}}       | 事件类型。                        |
| `bubbles` {{readonlyInline}}       | {{jsxref("Boolean")}}      | 该事件是否冒泡。                  |
| `cancelable` {{readonlyInline}}    | {{jsxref("Boolean")}}      | 该事件是否可取消默认行为。        |
| `relatedTarget` {{readonlyInline}} | {{domxref("EventTarget")}} | 获得焦点的对象，也可能为 `null`。 |

## 事件代理

要在祖先元素上处理后代元素的失焦，可以监听会冒泡的 [`focusout`](/zh-CN/docs/Web/API/Element/focusout_event) 事件。也可以监听 `blur`，并将 [`addEventListener()`](/zh-CN/docs/Web/API/EventTarget/addEventListener) 的第三个参数设为 `true`，以便在捕获阶段处理该事件。

### HTML

```html
<form id="form">
  <input type="text" placeholder="text input" />
  <input type="password" placeholder="password" />
</form>
```

### JavaScript

```js
var form = document.getElementById("form");
form.addEventListener(
  "focus",
  function (event) {
    event.target.style.background = "pink";
  },
  true,
);
form.addEventListener(
  "blur",
  function (event) {
    event.target.style.background = "";
  },
  true,
);
```

{{EmbedLiveSample('事件代理')}}

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 相关的事件

- [`focus`](/zh-CN/docs/Web/API/Element/focus_event)
- [`blur`](/zh-CN/docs/Web/API/Element/blur_event)
- [`focusin`](/zh-CN/docs/Web/API/Element/focusin_event)
- [`focusout`](/zh-CN/docs/Web/API/Element/focusout_event)

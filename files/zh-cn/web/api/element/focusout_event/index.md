---
title: focusout
slug: Web/API/Element/focusout_event
---

{{APIRef}}

当焦点从一个元素移到另一个元素时，原先获得焦点的元素会先收到 [`blur`](/zh-CN/docs/Web/API/Element/blur_event) 事件，随后收到 **`focusout`** 事件。`focusout` 会冒泡，因此可以在祖先元素上监听此事件。`focusout` 事件不可取消。

## 基本信息

- Specification
  - : [UI Events](https://w3c.github.io/uievents/#event-type-focusout)
- Interface
  - : {{domxref("FocusEvent")}}
- Bubbles
  - : Yes
- Cancelable
  - : No
- Target
  - : Element
- Default Action
  - : None.

## 属性

| Property                           | Type                                     | Description                                |
| ---------------------------------- | ---------------------------------------- | ------------------------------------------ |
| `target` {{readonlyInline}}        | {{domxref("EventTarget")}}               | Event target losing focus.                 |
| `type` {{readonlyInline}}          | {{jsxref("String")}}                     | The type of event.                         |
| `bubbles` {{readonlyInline}}       | {{jsxref("Boolean")}}                    | Whether the event normally bubbles or not. |
| `cancelable` {{readonlyInline}}    | {{jsxref("Boolean")}}                    | Whether the event is cancellable or not.   |
| `relatedTarget` {{readonlyInline}} | {{domxref("EventTarget")}} (DOM element) | Event target receiving focus.              |

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 相关事件

- [`focus`](/zh-CN/docs/Web/API/Element/focus_event)
- [`blur`](/zh-CN/docs/Web/API/Element/blur_event)
- [`focusin`](/zh-CN/docs/Web/API/Element/focusin_event)
- [`focusout`](/zh-CN/docs/Web/API/Element/focusout_event)

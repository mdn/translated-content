---
title: Element：hasPointerCapture() 方法
short-title: hasPointerCapture()
slug: Web/API/Element/hasPointerCapture
l10n:
  sourceCommit: 06bb5f22d50ff3579a12aebf7e8c9f02cfa2468b
---

{{APIRef("DOM")}}

{{domxref("Element")}} 接口的 **`hasPointerCapture()`** 方法检查调用该方法的元素是否对由给定指针 ID 标识的指针拥有[指针捕捉](/zh-CN/docs/Web/API/Pointer_events#指针捕捉)。

## 语法

```js-nolint
hasPointerCapture(pointerId)
```

### 参数

- `pointerId`
  - : {{domxref("PointerEvent")}} 对象的 {{domxref("PointerEvent.pointerId", "pointerId")}}。

### 返回值

一个布尔值——如果元素对由给定指针 ID 标识的指针拥有指针捕捉，则为 `true`，否则为 `false`。

## 示例

```html
<div id="target">使用指针触碰此元素。</div>
```

```js
const el = document.getElementById("target");
el.addEventListener("pointerdown", (ev) => {
  // 元素“target”将接收/捕捉后续的事件
  el.setPointerCapture(ev.pointerId);

  // …

  // 检查元素是否仍然拥有指针捕捉
  const pointerCap = el.hasPointerCapture(ev.pointerId);
  if (pointerCap) {
    // 我们仍然拥有指针捕捉
  } else {
    // 糟糕，我们失去了指针捕捉！
  }
});
```

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 参见

- {{ domxref("Element.setPointerCapture()")}}
- {{ domxref("Element.releasePointerCapture()")}}
- {{ domxref("Pointer_events","Pointer Events", "", 1) }}

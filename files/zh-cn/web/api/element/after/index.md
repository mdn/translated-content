---
title: Element：after() 方法
short-title: after()
slug: Web/API/Element/after
l10n:
  sourceCommit: 83abbf83add0cd101b13f747bf52da0ff4b51bf8
---

{{APIRef("DOM")}}

{{domxref("Element")}} 接口的 **`after()`** 方法会在 `Element` 父节点的子节点列表中插入一组 {{domxref("Node")}} 对象或字符串。插入位置为该节点之后。字符串会以 {{domxref("Text")}} 节点的形式插入。如果 {{domxref("Node.parentNode", "parentNode")}} 为 `null`，则无事发生。

## 语法

```js-nolint
after(param1)
after(param1, param2)
after(param1, param2, /* …, */ paramN)
```

### 参数

- `param1`、…、`paramN`
  - : 一组准备插入的 {{domxref("Node")}} 对象或字符串。

### 返回值

无（{{jsxref("undefined")}}）。

### 异常

- `HierarchyRequestError` {{DOMxRef("DOMException")}}
  - : 当无法将节点插入到层次结构中的指定位置时抛出此异常。

## 示例

### 插入元素

```js
let container = document.createElement("div");
let p = document.createElement("p");
container.appendChild(p);
let span = document.createElement("span");

p.after(span);

console.log(container.outerHTML);
// "<div><p></p><span></span></div>"
```

### 插入文本

```js
const container = document.createElement("div");
const p = document.createElement("p");
container.appendChild(p);

p.after("文本");

console.log(container.outerHTML);
// "<div><p></p>文本</div>"
```

### 同时插入元素和文本

```js
const container = document.createElement("div");
const p = document.createElement("p");
container.appendChild(p);
const span = document.createElement("span");

p.after(span, "文本");

console.log(container.outerHTML);
// "<div><p></p><span></span>文本</div>"
```

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 参见

- {{domxref("Element.before()")}}
- {{domxref("Element.append()")}}
- {{domxref("Element.insertAdjacentElement()")}}
- {{domxref("CharacterData.after()")}}
- {{domxref("DocumentType.after()")}}
- {{domxref("Node.appendChild()")}}
- {{domxref("NodeList")}}

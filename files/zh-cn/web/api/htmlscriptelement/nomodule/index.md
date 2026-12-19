---
title: HTMLScriptElement：noModule 属性
short-title: noModule
slug: Web/API/HTMLScriptElement/noModule
l10n:
  sourceCommit: a16dd5636df94af17c519d5e1eaaaf967acd8203
---

{{APIRef("HTML DOM")}}

{{domxref("HTMLScriptElement")}} 接口的 **`noModule`** 属性是一个布尔值，用于指示在支持 [ES 模块](/zh-CN/docs/Web/JavaScript/Guide/Modules)的浏览器中是否应执行该脚本。实际上，它可用于为不支持 JavaScript 模块的旧版浏览器提供回退脚本。

它反映 {{HTMLElement("script")}} 元素的 `nomodule` 属性。

## 值

一个布尔值。`true` 表示该脚本在支持 ES 模块的浏览器中不应执行，`false` 表示应当执行。

## 示例

```html
<script id="el" nomodule>
  // 若浏览器支持 JavaScript 模块，则不会执行以下脚本。
  console.log("The browser does not support JavaScript modules");
</script>
```

```js
const el = document.getElementById("el");
console.log(el.noModule); // 输出：true
```

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

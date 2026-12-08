---
title: HTMLScriptElement：supports() 静态方法
short-title: supports()
slug: Web/API/HTMLScriptElement/supports_static
l10n:
  sourceCommit: 3e543cdfe8dddfb4774a64bf3decdcbab42a4111
---

{{APIRef("HTML DOM")}}

{{domxref("HTMLScriptElement")}} 接口的 **`supports()`** 静态方法提供了一种简单而一致的方法，可用于特性检测用户代理支持哪些类型的脚本。

该方法预计对经典脚本和模块脚本返回 `true`，这两类脚本已被大多数现代浏览器支持。

## 语法

```js-nolint
HTMLScriptElement.supports(type)
```

### 参数

- `type`
  - : 一个字符串字面量，用以指明需检测支持的脚本类型。
    支持的取值区分大小写，包括：
    - `"classic"`
      - : 测试是否支持*经典脚本*。
        “经典”脚本是早于模块脚本的普通/传统 JavaScript 文件。
    - `"module"`
      - : 测试是否支持[模块脚本](/zh-CN/docs/Web/JavaScript/Guide/Modules)。
    - `"importmap"`
      - : 测试是否支持[导入映射](/zh-CN/docs/Web/HTML/Reference/Elements/script/type/importmap)。
    - `"speculationrules"`
      - : 测试是否支持并启用了[推测规则](/zh-CN/docs/Web/API/Speculation_Rules_API)。

    任何其他值都会使该方法返回 `false`。

### 返回值

当指定的脚本类型受支持时返回 `true`，否则返回 `false`。

## 示例

下面的代码演示了如何检查 `HTMLScriptElement.supports()` 是否已定义，并在已定义时用它测试是否支持特定类型的脚本。

```js
const log = document.getElementById("log");

function checkSupport(type) {
  const result = HTMLScriptElement.supports(type) ? "true" : "false";
  log.textContent += `HTMLScriptElement.supports('${type}') is ${result}\n`;
}

if (typeof HTMLScriptElement.supports === "undefined") {
  log.textContent = "HTMLScriptElement.supports() method is not supported";
} else {
  // 检查是否支持各种脚本类型
  checkSupport("module");
  checkSupport("classic");
  checkSupport("importmap");
  checkSupport("speculationrules");
  // 其他任何值都会使该方法返回 false
  checkSupport("anything else");
}
```

```html hidden
<textarea id="log" rows="6" cols="80"></textarea>
```

{{ EmbedLiveSample('Examples') }}

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 参见

- {{domxref("HTMLScriptElement")}}
- {{HTMLElement("script")}}
- [JavaScript 模块](/zh-CN/docs/Web/JavaScript/Guide/Modules)
- {{domxref("Worker/Worker","Worker")}} 构造函数

---
title: Error.stackTraceLimit
short-title: stackTraceLimit
slug: Web/JavaScript/Reference/Global_Objects/Error/stackTraceLimit
status:
  - non-standard
l10n:
  sourceCommit: 544b843570cb08d1474cfc5ec03ffb9f4edc0166
---

{{Non-standard_Header}}

> [!NOTE]
> 该特性是目前非标准的 [V8 堆栈跟踪 API](https://v8.dev/docs/stack-trace-api) 的一部分。不过，出于兼容性原因，JavaScriptCore 也实现了它。

**`Error.stackTraceLimit`** 静态数据属性表示错误的堆栈跟踪最多会捕获多少个堆栈帧。用户代码可以设置它来改变引擎行为。

一般来说，_读取_ 这个属性并没有太大用处，但你可以将其 _设置_ 为新值。将其设为更大的值有助于调试，因为可以看到更多调用栈；将其设为更小的值可以减少捕获的堆栈量，从而提升性能。

## 值

一个整数，表示错误的堆栈跟踪最多可捕获的堆栈帧数量。

{{js_property_attributes(1, 1, 1)}}

## 描述

由于 `stackTraceLimit` 是 `Error` 的静态属性，你应始终将其用作 `Error.stackTraceLimit`，而不是你创建的某个 `Error` 对象上的属性。如果你只想为单个错误自定义堆栈跟踪，可能需要先设置该属性、创建错误，再把该属性重置为原始值。

## 示例

### 设置 Error.stackTraceLimit

这段代码即使在不支持 `Error.stackTraceLimit` 的环境中运行也是安全的，因为它不会读取该属性，只会设置它，而不支持该属性的引擎会忽略这项设置。

```js
Error.stackTraceLimit = 2;
const a = () => b();
const b = () => c();
const c = () => d();
const d = () => e();
const e = () => {
  throw new Error("My error");
};
try {
  a();
} catch (e) {
  console.log(e.stack);
}
// 在支持的引擎中只有两帧；在其他引擎中会显示全部帧
```

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 参见

- {{jsxref("Error.prototype.stack")}}
- {{jsxref("Error.captureStackTrace()")}}
- [堆栈跟踪 API](https://v8.dev/docs/stack-trace-api)（V8 文档）

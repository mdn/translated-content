---
title: Error.isError()
short-title: isError()
slug: Web/JavaScript/Reference/Global_Objects/Error/isError
l10n:
  sourceCommit: 9de14917b151f7db567a65d44c2685cea754b12a
---

**`Error.isError()`** 静态方法用于判断传入的值是否为 {{jsxref("Error")}}。

## 语法

```js-nolint
Error.isError(value)
```

### 参数

- `value`
  - : 要检查的值。

### 返回值

如果 `value` 是 {{jsxref("Error")}}，则返回 `true`；否则返回 `false`。

## 描述

`Error.isError()` 会检查传入值是否为 {{jsxref("Error")}}。它通过对一个由 {{jsxref("Error/Error", "Error()")}} 构造函数初始化的私有字段执行 _品牌检查（branded check）_ 来完成这一点。
这与 {{jsxref("Array.isArray()")}} 使用的是同一种机制，而后者又与 [`in`](/zh-CN/docs/Web/JavaScript/Reference/Operators/in) 运算符使用的机制类似。

与 [`instanceof Error`](/zh-CN/docs/Web/JavaScript/Reference/Operators/instanceof) 相比，它是更稳健的替代方案，因为它可以避免假阳性和假阴性：

- `Error.isError()` 会拒绝并非真实 `Error` 实例的值，即使它们的原型链中存在 `Error.prototype`——而 `instanceof Error` 会因为检查原型链而接受这些值。
- `Error.isError()` 会接受在另一个 realm 中构造的 `Error` 对象——`instanceof Error` 对这些对象会返回 `false`，因为不同 realm 中 `Error` 构造函数的标识不同。

对于 {{domxref("DOMException")}} 实例，`Error.isError()` 会返回 `true`。这是因为尽管规范并未将 `DOMException` 定义为 `Error` 的真实子类（`Error` 构造函数不是 `DOMException` 构造函数的原型），但在所有品牌检查场景中，`DOMException` 仍表现得像 `Error`。

## 示例

### 使用 Error.isError()

```js
// 以下调用都返回 true
Error.isError(new Error());
Error.isError(new TypeError());
Error.isError(new DOMException());
try {
  1 + 1n;
} catch (e) {
  console.log(Error.isError(e)); // 该操作抛出了 TypeError，因此这里返回 true
}

// 以下调用都返回 false
Error.isError();
Error.isError({});
Error.isError(null);
Error.isError(undefined);
Error.isError(17);
Error.isError("Error");
Error.isError(true);
Error.isError(false);
// 这不是错误对象，因为该对象不包含由 Error 构造函数
// 初始化的私有字段
Error.isError({ __proto__: Error.prototype });
```

### instanceof 与 Error.isError()

检查 `Error` 实例时，优先使用 `Error.isError()` 而非 `instanceof`，因为它可以跨 realm 工作。

```js
const iframe = document.createElement("iframe");
document.body.appendChild(iframe);
const xError = window.frames[window.frames.length - 1].Error;
const error = new xError();

// 正确检查 Error
Error.isError(error); // true
// error 的原型是 xError.prototype，
// 它与 Error.prototype 是不同对象
error instanceof Error; // false
```

### 规范化捕获到的错误

你可以使用 `Error.isError()` 检测捕获到的值是否是错误，并将其规范化为错误对象。

```js
try {
  throw "糟糕；这不是 Error 对象";
} catch (e) {
  if (!Error.isError(e)) {
    e = new Error(e);
  }
  console.error(e.message);
}
```

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 参见

- [`core-js` 中 `Error.isError` 的 polyfill](https://core-js.io/docs/features/ecmascript/error)
- [`es-shims` 的 `Error.isError` polyfill](https://www.npmjs.com/package/error.iserror)
- {{jsxref("Error")}}

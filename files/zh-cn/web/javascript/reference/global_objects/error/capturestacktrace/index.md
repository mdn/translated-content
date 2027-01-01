---
title: Error.captureStackTrace()
short-title: captureStackTrace()
slug: Web/JavaScript/Reference/Global_Objects/Error/captureStackTrace
l10n:
  sourceCommit: 544b843570cb08d1474cfc5ec03ffb9f4edc0166
---

**`Error.captureStackTrace()`** 静态方法会在提供的对象上安装堆栈跟踪信息，并将其保存为 [`stack`](/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Error/stack) 属性。

## 语法

```js-nolint
Error.captureStackTrace(object)
Error.captureStackTrace(object, constructor)
```

### 参数

- `object`
  - : 要添加 `stack` 属性的对象。
- `constructor` {{optional_inline}}
  - : 一个函数，通常是创建 `object` 的构造函数。在收集堆栈跟踪时，堆栈跟踪中会省略该函数最上层调用之上的所有帧，包括该调用本身。

### 返回值

无（{{jsxref("undefined")}}）。

`object` 会被原地修改，并新增一个名为 `stack` 的自有属性，其字符串值遵循与 {{jsxref("Error.prototype.stack")}} 相同的格式。该属性不可枚举且可配置。在 V8 中，它是一个 getter-setter 对；在 SpiderMonkey 和 JavaScriptCore 中，它是一个可写的数据属性。

## 示例

### 使用 Error.captureStackTrace()

`getStack()` 实用函数会返回调用该函数时的当前堆栈跟踪，并从堆栈中移除自身。它的调试用途与 {{domxref("console.trace()")}} 相同，但可以让你在其他位置输出字符串。需要注意的是，该函数不会为此目的构造 `Error` 实例，而是在普通对象上安装 `stack` 属性，这对我们的目的来说效率更高。通常，你会在那些打算作为错误抛出的对象上调用 `Error.captureStackTrace()`，如下一个示例所示。

```js
function getStack() {
  const obj = {};
  if ("captureStackTrace" in Error) {
    // 避免 getStack 本身出现在堆栈跟踪中
    Error.captureStackTrace(obj, getStack);
  }
  return obj.stack;
}

function foo() {
  console.log(getStack());
}

foo();
// Error
//     at foo (<anonymous>:8:15)
//     at <anonymous>:11:1
```

### 在自定义错误对象上安装堆栈跟踪

`Error.captureStackTrace()` 的主要用途是在自定义错误对象上安装堆栈跟踪。通常，你可以通过扩展 `Error` 类来定义[自定义错误](/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Error#自定义错误类型)，这样会通过继承自动提供 `stack` 属性。然而，默认堆栈跟踪的问题在于它包含构造函数调用本身，这会暴露实现细节。你可以使用 `Error.captureStackTrace()` 来避免这个问题，即使自定义错误不继承自 `Error`，也可以安装堆栈跟踪。

```js
class MyError extends Error {
  constructor(message, options) {
    super(message, options);
    if ("captureStackTrace" in Error) {
      // 避免 MyError 本身出现在堆栈跟踪中
      Error.captureStackTrace(this, MyError);
    }
  }
}

const myError = new MyError("Something went wrong");
console.log(myError.stack);
// Error: Something went wrong
//     at <anonymous>:8:17
```

请注意，即使此处不调用 `Error.captureStackTrace()`，如果构造函数继承自 `Error`，某些引擎也足够智能，能够避免在堆栈跟踪中显示 `MyError`。对于由于某种原因不继承自 `Error` 的自定义错误，调用 `Error.captureStackTrace()` 就更为重要。

```js
class MyError {
  constructor(message) {
    this.message = message;
    if ("captureStackTrace" in Error) {
      // 避免 MyError 本身出现在堆栈跟踪中
      Error.captureStackTrace(this, MyError);
    }
  }
}

const myError = new MyError("Something went wrong");
console.log(myError.stack);
// Error: Something went wrong
//     at <anonymous>:8:17
```

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 参见

- {{jsxref("Error.prototype.stack")}}
- {{jsxref("Error.stackTraceLimit")}}
- [堆栈跟踪 API](https://v8.dev/docs/stack-trace-api)（V8 文档）

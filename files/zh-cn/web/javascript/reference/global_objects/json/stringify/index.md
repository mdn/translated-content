---
title: JSON.stringify()
short-title: stringify()
slug: Web/JavaScript/Reference/Global_Objects/JSON/stringify
l10n:
  sourceCommit: 3a061800baabae929905300241d10654e2375443
---

**`JSON.stringify()`** 静态方法将一个 JavaScript 值转换为 JSON 字符串。如果指定了 replacer 函数，则可以选择性地替换值；如果指定了 replacer 数组，则可以选择性地只包含指定的属性。

{{InteractiveExample("JavaScript Demo: JSON.stringify()", "taller")}}

```js interactive-example
console.log(JSON.stringify({ x: 5, y: 6 }));
// 预期输出：'{"x":5,"y":6}'

console.log(
  JSON.stringify([new Number(3), new String("false"), new Boolean(false)]),
);
// 预期输出：'[3,"false",false]'

console.log(JSON.stringify({ x: [10, undefined, function () {}, Symbol("")] }));
// 预期输出：'{"x":[10,null,null,null]}'

console.log(JSON.stringify(new Date(2006, 0, 2, 15, 4, 5)));
// 预期输出（UTC）：'"2006-01-02T15:04:05.000Z"'
```

## 语法

```js-nolint
JSON.stringify(value)
JSON.stringify(value, replacer)
JSON.stringify(value, replacer, space)
```

### 参数

- `value`
  - : 要转换为 JSON 字符串的值。
- `replacer` {{optional_inline}}
  - : 用于改变序列化过程行为的函数，或由字符串和数字组成的数组，用于指定要包含在输出中的 `value` 属性。如果 `replacer` 是数组，则数组中所有非字符串或数字（包括原始值或包装对象）的元素（包括 {{jsxref("Symbol")}} 值）都会被完全忽略。如果 `replacer` 既不是函数也不是数组（例如 [`null`](/zh-CN/docs/Web/JavaScript/Reference/Operators/null) 或未提供），则对象中所有字符串键属性都会包含在生成的 JSON 字符串中。
- `space` {{optional_inline}}
  - : 用于在输出的 JSON 字符串中插入空白（包括缩进、换行符等）的字符串或数字，以提高可读性。

    如果是数字，则表示缩进所使用的空格数量，最大为 10（即大于 `10` 的数字会被视为 `10`）。小于 1 的值表示不使用空格。

    如果是字符串，则该字符串（如果长度超过 10 个字符，则只使用前 10 个字符）会插入到每个嵌套对象或数组的前面。

    如果 `space` 既不是字符串也不是数字（可以是原始值或包装对象），例如 [`null`](/zh-CN/docs/Web/JavaScript/Reference/Operators/null) 或未提供，则不使用空格。

### 返回值

表示给定值的 JSON 字符串，或者 `undefined`。

### 异常

- {{jsxref("TypeError")}}
  - : 在以下任一情况下抛出：
    - `value` 包含循环引用。
    - 遇到 {{jsxref("BigInt")}} 值。

## 描述

`JSON.stringify()` 将值转换为该值所表示的 JSON 形式。值按以下方式序列化：

- {{jsxref("Boolean")}}、{{jsxref("Number")}}、{{jsxref("String")}} 和 {{jsxref("BigInt")}}（可通过 [`Object()`](/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Object/Object) 获取）包装对象在序列化时会按照传统的转换语义转换为对应的原始值。{{jsxref("Symbol")}} 包装对象（可通过 [`Object()`](/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Object/Object) 获取）则会被视为普通对象。
- 尝试序列化 {{jsxref("BigInt")}} 值会抛出异常。不过，如果该 BigInt 具有 `toJSON()` 方法（通过猴子补丁，例如 `BigInt.prototype.toJSON = ...`），该方法可以提供序列化结果。这一限制确保用户始终会明确提供合适的序列化（以及很可能随之对应的反序列化）行为。
- {{jsxref("undefined")}}、{{jsxref("Function")}} 和 {{jsxref("Symbol")}} 值不是有效的 JSON 值。如果转换过程中遇到这些值，当它们位于对象中时会被省略，位于数组中时会转换为 [`null`](/zh-CN/docs/Web/JavaScript/Reference/Operators/null)。当传入纯值（如 `JSON.stringify(() => {})` 或 `JSON.stringify(undefined)`）时，`JSON.stringify()` 会返回 `undefined`。
- 数值 {{jsxref("Infinity")}} 和 {{jsxref("NaN")}} 以及 [`null`](/zh-CN/docs/Web/JavaScript/Reference/Operators/null) 都会被视为 `null`。（但与上一点中的值不同，它们不会被省略。）
- 数组会被序列化为数组（用方括号包裹）。只有介于 0 和 `length - 1`（含）之间的数组索引会被序列化；其他属性会被忽略。
- 使用 {{jsxref("JSON.rawJSON()")}} 创建的特殊原始 JSON 对象会被序列化为其包含的原始 JSON 文本（通过访问其 `rawJSON` 属性）。
- 对于其他对象：
  - 即使使用 [`replacer`](#replacer-参数) 参数，所有以 {{jsxref("Symbol")}} 为键的属性也都会被完全忽略。

  - 如果值具有 `toJSON()` 方法，则该方法负责定义要序列化的数据。序列化的不是对象本身，而是调用 `toJSON()` 后返回的值。`JSON.stringify()` 调用 `toJSON` 时会传入一个参数 `key`，其语义与 [`replacer`](#replacer-参数) 函数的 `key` 参数相同：
    - 如果该对象是属性值，则为属性名
    - 如果该对象位于数组中，则为数组索引（字符串形式）
    - 如果直接对该对象调用 `JSON.stringify()`，则为空字符串

    所有 {{jsxref("Temporal")}} 对象都实现了 `toJSON()` 方法，该方法返回一个字符串（与调用 `toString()` 相同）。因此，它们会被序列化为字符串。同样，{{jsxref("Date")}} 对象实现了 `toJSON()`，该方法的返回值与 [`toISOString()`](/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Date/toISOString) 相同。

  - 只会遍历[可枚举自有属性](/zh-CN/docs/Web/JavaScript/Guide/Enumerability_and_ownership_of_properties)。这意味着 {{jsxref("Map")}}、{{jsxref("Set")}} 等会变成 `"{}"`。你可以使用 [`replacer`](#replacer-参数) 参数，将它们序列化为更实用的数据。

    属性会按照与 [`Object.keys()`](/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Object/keys) 相同的算法遍历，属性顺序明确且在不同实现中保持稳定。例如，对同一个对象调用 `JSON.stringify` 始终会生成相同的字符串，而 `JSON.parse(JSON.stringify(obj))` 所得到的对象，其键顺序与原始对象相同（前提是该对象完全可序列化为 JSON）。

### replacer 参数

`replacer` 参数可以是函数，也可以是数组。

作为数组时，其元素表示对象中应包含在最终 JSON 字符串里的属性名称。只有字符串和数字值会被考虑；symbol 键会被忽略。

作为函数时，它接收两个参数：正在序列化的 `key` 和 `value`。找到该键的对象会作为 `replacer` 的 `this` 上下文。

`replacer` 函数也会被调用一次，参数为正在序列化的初始对象，此时 `key` 是空字符串（`""`）。随后，它会对对象或数组中的每个属性依次调用。数组索引会以字符串形式作为 `key` 提供。当前属性值会被 `replacer` 的返回值替换后再序列化。这意味着：

- 如果返回数字、字符串、布尔值或 `null`，该值会直接作为属性值序列化。（返回 BigInt 同样会抛出异常。）
- 如果返回 {{jsxref("Function")}}、{{jsxref("Symbol")}} 或 {{jsxref("undefined")}}，该属性不会包含在输出中。
- 如果返回其他对象，该对象会递归序列化，并对其每个属性调用 `replacer` 函数。

> [!NOTE]
> 解析由 `replacer` 函数生成的 JSON 时，你可能需要使用 [`reviver`](/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/JSON/parse#使用_reviver_参数) 参数执行反向操作。

通常情况下，数组元素的索引不会改变（即使元素是函数等无效值，也会变成 `null` 而不会被省略）。使用 `replacer` 函数时，可以通过返回一个不同的数组来控制数组元素的顺序。

### space 参数

`space` 参数可用于控制最终字符串中的空格。

- 如果是数字，序列化时的每一级都会缩进指定数量的空格。
- 如果是字符串，序列化时的每一级都会使用该字符串缩进。

缩进级别最多为 10 个字符。数字形式的 `space` 会限制为 10，字符串形式的 `space` 会截断为 10 个字符。

## 示例

### 使用 JSON.stringify

```js
JSON.stringify({}); // '{}'
JSON.stringify(true); // 'true'
JSON.stringify("foo"); // '"foo"'
JSON.stringify([1, "false", false]); // '[1,"false",false]'
JSON.stringify([NaN, null, Infinity]); // '[null,null,null]'
JSON.stringify({ x: 5 }); // '{"x":5}'

JSON.stringify(new Date(1906, 0, 2, 15, 4, 5));
// '"1906-01-02T15:04:05.000Z"'

JSON.stringify({ x: 5, y: 6 });
// '{"x":5,"y":6}'
JSON.stringify([new Number(3), new String("false"), new Boolean(false)]);
// '[3,"false",false]'

// 字符串键形式的数组元素不可枚举，在 JSON 中没有意义
const a = ["foo", "bar"];
a["baz"] = "quux"; // a: [ 0: 'foo', 1: 'bar', baz: 'quux' ]
JSON.stringify(a);
// '["foo","bar"]'

JSON.stringify({ x: [10, undefined, function () {}, Symbol("")] });
// '{"x":[10,null,null,null]}'

// 标准数据结构
JSON.stringify([
  new Set([1]),
  new Map([[1, 2]]),
  new WeakSet([{ a: 1 }]),
  new WeakMap([[{ a: 1 }, 2]]),
]);
// '[{},{},{},{}]'

// 类型化数组
JSON.stringify([new Int8Array([1]), new Int16Array([1]), new Int32Array([1])]);
// '[{"0":1},{"0":1},{"0":1}]'
JSON.stringify([
  new Uint8Array([1]),
  new Uint8ClampedArray([1]),
  new Uint16Array([1]),
  new Uint32Array([1]),
]);
// '[{"0":1},{"0":1},{"0":1},{"0":1}]'
JSON.stringify([new Float32Array([1]), new Float64Array([1])]);
// '[{"0":1},{"0":1}]'

// toJSON()
JSON.stringify({
  x: 5,
  y: 6,
  toJSON() {
    return this.x + this.y;
  },
});
// '11'

// Symbol：
JSON.stringify({ x: undefined, y: Object, z: Symbol("") });
// '{}'
JSON.stringify({ [Symbol("foo")]: "foo" });
// '{}'
JSON.stringify({ [Symbol.for("foo")]: "foo" }, [Symbol.for("foo")]);
// '{}'
JSON.stringify({ [Symbol.for("foo")]: "foo" }, (k, v) => {
  if (typeof k === "symbol") {
    return "a symbol";
  }
});
// undefined

// 不可枚举属性：
JSON.stringify(
  Object.create(null, {
    x: { value: "x", enumerable: false },
    y: { value: "y", enumerable: true },
  }),
);
// '{"y":"y"}'

// BigInt 值会抛出异常
JSON.stringify({ x: 2n });
// TypeError: BigInt value can't be serialized in JSON
```

### 使用函数作为 replacer

```js
function replacer(key, value) {
  // 筛选掉属性
  if (typeof value === "string") {
    return undefined;
  }
  return value;
}

const foo = {
  foundation: "Mozilla",
  model: "box",
  week: 45,
  transport: "car",
  month: 7,
};
JSON.stringify(foo, replacer);
// '{"week":45,"month":7}'
```

如果希望 `replacer` 区分初始对象和键名为空字符串的属性（因为两者都会得到空字符串作为键，并且可能得到一个对象作为值），则需要记录迭代次数（如果已超过第一次迭代，说明这是真正的空字符串键）。

```js
function makeReplacer() {
  let isInitial = true;

  return (key, value) => {
    if (isInitial) {
      isInitial = false;
      return value;
    }
    if (key === "") {
      // 省略名称为 "" 的所有属性（初始对象除外）
      return undefined;
    }
    return value;
  };
}

const replacer = makeReplacer();
console.log(JSON.stringify({ "": 1, b: 2 }, replacer)); // "{"b":2}"
```

### 使用数组作为 replacer

```js
const foo = {
  foundation: "Mozilla",
  model: "box",
  week: 45,
  transport: "car",
  month: 7,
};

JSON.stringify(foo, ["week", "month"]);
// '{"week":45,"month":7}'，只保留 "week" 和 "month" 属性
```

### 使用 space 参数

使用一个空格缩进输出：

```js
console.log(JSON.stringify({ a: 2 }, null, " "));
/*
{
 "a": 2
}
*/
```

使用制表符可以模拟标准的美化输出效果：

<!-- markdownlint-disable MD010 -->

```js
console.log(JSON.stringify({ uno: 1, dos: 2 }, null, "\t"));
/*
{
	"uno": 1,
	"dos": 2
}
*/
```

<!-- markdownlint-enable MD010 -->

### toJSON() 的行为

为对象定义 `toJSON()` 可以覆盖其序列化行为。

```js
const obj = {
  data: "data",

  toJSON(key) {
    return key ? `Now I am a nested object under key '${key}'` : this;
  },
};

JSON.stringify(obj);
// '{"data":"data"}'

JSON.stringify({ obj });
// '{"obj":"Now I am a nested object under key 'obj'"}'

JSON.stringify([obj]);
// '["Now I am a nested object under key '0'"]'
```

### 序列化循环引用的问题

由于 [JSON 格式](https://www.json.org/) 不支持对象引用（虽然存在一个 [IETF 草案](https://datatracker.ietf.org/doc/html/draft-pbryan-zyp-json-ref-03)），尝试编码具有循环引用的对象时会抛出 {{jsxref("TypeError")}}。

```js example-bad
const circularReference = {};
circularReference.myself = circularReference;

// 序列化循环引用会抛出 "TypeError: cyclic object value"
JSON.stringify(circularReference);
```

要序列化循环引用，可以使用支持此功能的库（例如 Douglas Crockford 的 [cycle.js](https://github.com/douglascrockford/JSON-js/blob/master/cycle.js)），也可以自行实现；这通常需要查找循环引用，并将其替换为可序列化的值（或移除）。

如果使用 `JSON.stringify()` 深拷贝对象，也可以改用支持循环引用的 {{DOMxRef("Window.structuredClone", "structuredClone()")}}。JavaScript 引擎提供的二进制序列化 API（例如 [`v8.serialize()`](https://nodejs.org/api/v8.html#v8serializevalue)）也支持循环引用。

### 将 JSON.stringify() 与 localStorage 一起使用

下面的示例展示了如何使用 `JSON.stringify()` 存储用户创建的对象，使其在浏览器关闭后仍可恢复：

```js
// 创建一个示例 JSON 对象
const session = {
  screens: [],
  state: true,
};
session.screens.push({ name: "screenA", width: 450, height: 250 });
session.screens.push({ name: "screenB", width: 650, height: 350 });
session.screens.push({ name: "screenC", width: 750, height: 120 });
session.screens.push({ name: "screenD", width: 250, height: 60 });
session.screens.push({ name: "screenE", width: 390, height: 120 });
session.screens.push({ name: "screenF", width: 1240, height: 650 });

// 使用 JSON.stringify() 将对象转换为 JSON 字符串，
// 然后以 session 为名称存入 localStorage
localStorage.setItem("session", JSON.stringify(session));

// 将通过 JSON.stringify() 生成并保存到 localStorage 的字符串
// 再次转换为 JSON 对象
const restoredSession = JSON.parse(localStorage.getItem("session"));

// restoredSession 变量现在包含保存在 localStorage 中的对象
console.log(restoredSession);
```

### 格式良好的 JSON.stringify()

实现了[格式良好的 JSON.stringify 规范](https://github.com/tc39/proposal-well-formed-stringify)的引擎，会使用 Unicode 转义序列（而不是直接输出）来序列化单独代理项（U+D800 至 U+DFFF 范围内的任意码点）。在这一变更之前，此类字符串无法编码为有效的 UTF-8 或 UTF-16：

```js
JSON.stringify("\uD800"); // '"�"'
```

有了这一变更，`JSON.stringify()` 会使用可以编码为有效 UTF-8 或 UTF-16 的 JSON 转义序列来表示单独代理项：

```js
JSON.stringify("\uD800"); // '"\\ud800"'
```

只要将 `JSON.stringify()` 的结果传给 `JSON.parse()` 等能够接受任意有效 JSON 文本的 API，此变更就应保持向后兼容，因为这些 API 会将单独代理项的 Unicode 转义视为与代理项本身等价。*只有*直接解释 `JSON.stringify()` 的结果时，才需要仔细处理该方法对这些码点的两种可能编码。

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 参见

- [core-js 中现代 `JSON.stringify` 行为（symbol、格式良好的 Unicode、原始 JSON）的 polyfill](https://core-js.io/docs/features/ecmascript/json)
- {{jsxref("JSON.parse()")}}
- {{jsxref("JSON.rawJSON()")}}

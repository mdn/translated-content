---
title: Response：json() 静态方法
short-title: json()
slug: Web/API/Response/json_static
l10n:
  sourceCommit: 41a472e5bad6c6d2698d6e85c1172909cb102fa1
---

{{APIRef("Fetch API")}}{{AvailableInWorkers}}

{{domxref("Response")}} 接口的 **`json()`** 静态方法返回一个 `Response` 对象，其响应体为所提供的 JSON 数据，并且 {{HTTPHeader("Content-Type")}} 标头被设置为 `application/json`。响应状态、状态消息以及额外的标头也可以一并设置。

该方法让创建用于返回 JSON 编码数据的 `Response` 对象变得简单。例如，[Service Worker](/zh-CN/docs/Web/API/Service_Worker_API) 会拦截浏览器发起的 fetch 请求，并可能使用 `json()` 从缓存的 JSON 数据构造一个 `Response` 返回给主线程。`json()` 方法也可以用在服务端代码中，为[单页应用](/zh-CN/docs/Glossary/SPA)以及任何期望得到 JSON 响应的其他应用返回 JSON 数据。

## 语法

```js-nolint
Response.json(data)
Response.json(data, options)
```

### 参数

- `data`
  - : 用作响应体的 JSON 数据。
- `options` {{optional_inline}}
  - : 一个包含响应设置（状态码、状态文本和标头）的选项对象。它与 {{domxref("Response.Response", "Response()")}} 构造函数的 `options` 参数相同。
    - `status`
      - : 响应的状态码，例如 `200`。
    - `statusText`
      - : 与该状态码关联的状态消息。对于 `200` 状态，它可能是 `OK`。
    - `headers`
      - : 你想要添加到响应中的任意标头，包含在一个 {{domxref("Headers")}} 对象或由 {{jsxref("String")}} 键值对组成的对象字面量中（参见 [HTTP 标头](/zh-CN/docs/Web/HTTP/Reference/Headers)）。

### 返回值

一个 {{domxref("Response")}} 对象。

### 异常

- {{jsxref("TypeError")}}
  - : 当 `data` 无法转换为 JSON 字符串时抛出。如果数据是带有方法的 JavaScript 对象、含有循环引用的对象，或者传入的对象为 `undefined`，就可能发生这种情况。

## 示例

### 带 JSON 数据的响应

这个运行实例展示了如何创建一个 JSON 响应对象，并记录新创建的对象以供检查（记录代码已隐藏，因为它与主题无关）。

```html hidden
<pre id="log"></pre>
```

```js hidden
const logElement = document.getElementById("log");
function log(text) {
  logElement.innerText += `${text}\n`;
}

async function logResponse(response) {
  const responseText = await response.text();
  log(`body: ${responseText}`);
  response.headers.forEach((header) => log(`header: ${header}`));
  log(`status: ${response.status}`);
  log(`statusText: ${response.statusText}`);
  log(`type: ${response.type}`);
  log(`url: ${response.url}`);
  log(`ok: ${response.ok}`);
  log(`redirected: ${response.redirected}`);
  log(`bodyUsed: ${response.bodyUsed}`);
}
```

下面的代码创建了一个 `Response` 对象，其 JSON 响应体为 `{ my: "data" }`，并且标头被设置为 `application/json`。

```js
const jsonResponse = Response.json({ my: "data" });
logResponse(jsonResponse);
```

该对象具有以下属性。注意响应体和标头已按预期设置，并且默认状态为 `200`。

{{EmbedLiveSample('带 JSON 数据的响应','100%', '170')}}

### 带 JSON 数据和选项的响应

这个示例展示了如何创建一个带有 `status` 和 `statusText` 选项的 JSON 响应对象。

```html hidden
<pre id="log"></pre>
```

```js hidden
const logElement = document.getElementById("log");
function log(text) {
  logElement.innerText += `${text}\n`;
}

async function logResponse(response) {
  const responseText = await response.text();
  log(`body: ${responseText}`);
  response.headers.forEach((header) => log(`header: ${header}`));
  log(`status: ${response.status}`);
  log(`statusText: ${response.statusText}`);
  log(`type: ${response.type}`);
  log(`url: ${response.url}`);
  log(`ok: ${response.ok}`);
  log(`redirected: ${response.redirected}`);
  log(`bodyUsed: ${response.bodyUsed}`);
}
```

下面的代码创建了一个 `Response` 对象，其 JSON 响应体为 `{ some: "data", more: "information" }`，并且标头被设置为 `application/json`。它还会把状态设置为 `307`，并设置相应的状态文本（“Temporary Redirect”）。

```js
const jsonResponse = Response.json(
  { some: "data", more: "information" },
  { status: 307, statusText: "Temporary Redirect" },
);
logResponse(jsonResponse);
```

该对象具有以下属性，它们都按预期设置。注意，由于状态值不在 200 到 299 的范围内，响应的 `ok` 属性变成了 `false`。

{{EmbedLiveSample('带 JSON 数据和选项的响应','100%', '170')}}

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 参见

- [Service Worker API](/zh-CN/docs/Web/API/Service_Worker_API)

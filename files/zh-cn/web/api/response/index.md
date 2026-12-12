---
title: Response
slug: Web/API/Response
l10n:
  sourceCommit: ad1fac9d8dd0c9ab8f560e98c5c923559617ba54
---

{{APIRef("Fetch API")}}{{AvailableInWorkers}}

[Fetch API](/zh-CN/docs/Web/API/Fetch_API) 的 `Response` 接口呈现了对一次请求的响应数据。

你可以使用 {{domxref("Response.Response()")}} 构造函数来创建一个 `Response` 对象，但通常更可能遇到的情况是，其他的 API 操作返回了一个 Response 对象。例如一个 service worker 的 {{domxref("FetchEvent.respondWith")}}，或者一个简单的 {{domxref("Window/fetch", "fetch()")}}。

## 构造函数

- {{domxref("Response.Response","Response()")}}
  - : 创建一个新的 `Response` 对象。

## 实例属性

- {{domxref("Response.body")}} {{readonlyInline}}
  - : 一个简单的 getter，用于暴露一个 {{domxref("ReadableStream")}} 类型的 body 内容。
- {{domxref("Response.bodyUsed")}} {{readonlyInline}}
  - : 包含了一个{{jsxref("Boolean", "布尔值")}}来标示该 Response 是否读取过响应体。
- {{domxref("Response.headers")}} {{readonlyinline}}
  - : 包含此 Response 所关联的 {{domxref("Headers")}} 对象。
- {{domxref("Response.ok")}} {{readonlyinline}}
  - : 包含了一个布尔值，标示该 Response 成功（HTTP 状态码的范围在 200-299）。
- {{domxref("Response.redirected")}} {{ReadOnlyInline}}
  - : 表示该 Response 是否来自一个重定向，如果是的话，它的 URL 列表将会有多个条目。
- {{domxref("Response.status")}} {{readonlyinline}}
  - : 包含 Response 的状态码（例如 `200` 表示成功）。
- {{domxref("Response.statusText")}} {{readonlyinline}}
  - : 包含了与该 Response 状态码一致的状态信息（例如，OK 对应 `200`）。
- {{domxref("Response.type")}} {{readonlyinline}}
  - : 包含 Response 的类型（例如，`basic`、`cors`）。
- {{domxref("Response.url")}} {{readonlyinline}}
  - : 包含 Response 的 URL。

## 静态方法

- {{domxref("Response.error()")}}
  - : 返回一个绑定了网络错误的新的 `Response` 对象。
- {{domxref("Response.redirect()")}}
  - : 用另一个 URL 创建一个新的 `Response`。
- {{domxref("Response.json_static", "Response.json()")}}
  - : 返回一个新的 `Response` 对象，用于返回所提供的 JSON 编码数据。

## 实例方法

- {{domxref("Response.arrayBuffer()")}}
  - : 读取 {{domxref("Response")}} 对象并且将它设置为已读（因为 Responses 对象被设置为了 stream 的方式，所以它们只能被读取一次），并返回一个被解析为 {{jsxref("ArrayBuffer")}} 格式的 Promise 对象。
- {{domxref("Response.blob()")}}
  - : 读取 {{domxref("Response")}} 对象并且将它设置为已读（因为 Responses 对象被设置为了 stream 的方式，所以它们只能被读取一次），并返回一个被解析为 {{domxref("Blob")}} 格式的 Promise 对象。
- {{domxref("Response.bytes()")}}
  - : 返回一个 promise，其兑现为响应体的 {{jsxref("Uint8Array")}} 表示。
- {{domxref("Response.clone()")}}
  - : 创建一个 `Response` 对象的克隆。
- {{domxref("Response.formData()")}}
  - : 读取{{domxref("Response")}} 对象并且将它设置为已读（因为 Responses 对象被设置为了 stream 的方式，所以它们只能被读取一次），并返回一个被解析为 {{domxref("FormData")}} 格式的 Promise 对象。
- {{domxref("Response.json()")}}
  - : 读取 {{domxref("Response")}} 对象并且将它设置为已读（因为 Responses 对象被设置为了 stream 的方式，所以它们只能被读取一次），并返回一个被解析为 {{jsxref("JSON")}} 格式的 Promise 对象。
- {{domxref("Response.text()")}}
  - : 读取 {{domxref("Response")}} 对象并且将它设置为已读（因为 Responses 对象被设置为了 stream 的方式，所以它们只能被读取一次），并返回一个被解析为 {{jsxref("String")}} 格式的 Promise 对象。
- {{domxref("Response.textStream()")}} {{experimental_inline}}
  - : 返回一个 {{domxref("ReadableStream")}}，可用于以 UTF-8 分块读取响应体的内容。

## 示例

### 获取图片

在我们的[基础实例](https://github.com/mdn/dom-examples/tree/main/fetch/basic-fetch)（[点击运行](https://mdn.github.io/dom-examples/fetch/basic-fetch/)）中，我们使用了一个简单的函数调用，调用了 `fetch()` 函数来获取一张图片并将其显示在 HTML 的 IMG 标签中，`fetch()` 函数返回了一个 Promise，它使用与资源获取操作相关联的 Response 对象进行解析。你会注意到，由于我们正在请求一张图片，我们需要运行 {{domxref("Response.blob")}}，以为响应提供正确的 MIME 类型。

```js
const image = document.querySelector(".my-image");
fetch("flowers.jpg")
  .then((response) => {
    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }
    return response.blob();
  })
  .then((blob) => {
    const objectURL = URL.createObjectURL(blob);
    image.src = objectURL;
  })
  .catch((error) => {
    console.error("Error fetching the image:", error);
  });
```

你也可以使用 {{domxref("Response.Response()")}} 这样的构造方法，来创建自定义的 `Response` 对象：

```js
const response = new Response();
```

### PHP 调用

这里我们调用一个生成 JSON 字符串的 PHP 程序文件，并将结果显示为 JSON 值。

```js
// 使用 PHP 获取 JSON 的函数
const getJSON = async () => {
  // 生成 Response 对象
  const response = await fetch("getJSON.php");
  if (response.ok) {
    // 从响应体获取 JSON 值
    return response.json();
  }
  throw new Error("*** PHP file not found");
};

// 调用该函数，并将结果或错误消息输出到控制台
getJSON()
  .then((result) => console.log(result))
  .catch((error) => console.error(error));
```

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 参见

- [ServiceWorker API](/zh-CN/docs/Web/API/Service_Worker_API)
- [HTTP 访问控制（CORS）](/zh-CN/docs/Web/HTTP/Guides/CORS)
- [HTTP](/zh-CN/docs/Web/HTTP)

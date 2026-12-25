---
title: HTMLVideoElement：width 属性
short-title: width
slug: Web/API/HTMLVideoElement/width
l10n:
  sourceCommit: 33b0a16f58b83a24a682b469e58f6b78713d0258
---

{{APIRef("HTML DOM")}}

{{domxref("HTMLVideoElement")}} 接口的 **`width`** 属性返回一个反映 {{HTMLElement("video")}} 元素的 `width` 属性的整数，用于指定以 CSS 像素表示的资源的显示宽度。

## 值

一个正整数或 0。

## 示例

```html
<video id="media" width="800" height="600"></video>
```

```js
const el = document.getElementById("media");
console.log(el.width); // 输出：800
```

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 参见

- {{domxref("HTMLCanvasElement.width")}}
- {{domxref("HTMLEmbedElement.width")}}
- {{domxref("HTMLIFrameElement.width")}}
- {{domxref("HTMLImageElement.width")}}
- {{domxref("HTMLObjectElement.width")}}
- {{domxref("HTMLSourceElement.width")}}

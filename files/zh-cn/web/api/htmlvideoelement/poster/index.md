---
title: HTMLVideoElement：poster 属性
short-title: poster
slug: Web/API/HTMLVideoElement/poster
l10n:
  sourceCommit: 85e913af9f01e216149d3381586eb0c784fefff7
---

{{APIRef("HTML DOM")}}

**{{domxref("HTMLVideoElement")}}** 接口的 **`poster`** 属性是一个字符串，在没有可用视频数据时，它反映所显示的图像的 URL。如果该属性不是有效的 URL，则不会显示海报帧。

它反映 {{HTMLElement("video")}} 元素的 `poster` 属性。

## 值

一个字符串。

## 示例

```html
<video
  id="media"
  src="https://example.com/video.mp4"
  poster="https://example.com/poster.jpg"></video>
```

```js
const el = document.getElementById("media");
console.log(el.poster); // 输出："https://example.com/poster.jpg"
```

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

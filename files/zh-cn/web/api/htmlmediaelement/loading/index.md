---
title: HTMLMediaElement：loading 属性
short-title: loading
slug: Web/API/HTMLMediaElement/loading
l10n:
  sourceCommit: 3d7c7d4e151ff1b578bef4eff10c201b761a9d7d
---

{{APIRef("HTML DOM")}}{{SeeCompatTable}}

{{domxref("HTMLMediaElement")}} 接口的 **`loading`** 属性会提示浏览器如何加载目前位于窗口的{{Glossary("visual viewport", "可视视口")}}之外的媒体。它将媒体的加载推迟到预期需要之时，而不是在页面初始加载时立即加载，从而有助于优化文档内容的加载。该属性反映 `<audio>` 元素的 [`loading`](/zh-CN/docs/Web/HTML/Reference/Elements/audio#loading) 内容属性或 `<video>` 元素的 [`loading`](/zh-CN/docs/Web/HTML/Reference/Elements/video#loading) 内容属性。

## 值

一个取值为 `eager` 或 `lazy` 的字符串。二者的含义参见 HTML 的 [`<audio loading>`](/zh-CN/docs/Web/HTML/Reference/Elements/audio#loading) 或 [`<video loading>`](/zh-CN/docs/Web/HTML/Reference/Elements/video#loading) 参考文档。

## 示例

### 基本用法

下面的 `addVideoToList()` 函数会向列表中添加一个视频缩略图，并用懒加载来避免在真正需要之前就从网络加载视频。

```js
function addVideoToList(url) {
  const list = document.querySelector("div.video-list");

  const newItem = document.createElement("div");
  newItem.className = "video-item";

  const newVideo = document.createElement("video");

  // 若浏览器支持，则使用懒加载
  if ("loading" in HTMLVideoElement.prototype) {
    newVideo.loading = "lazy";
  } else {
    // 若不支持原生懒加载，你可以考虑其他替代方案，
    // 不过作为渐进增强，这样处理或许也无妨。
  }

  newVideo.width = 320;
  newVideo.height = 240;
  newVideo.src = url;

  newItem.appendChild(newVideo);
  list.appendChild(newItem);
}
```

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 参见

- {{HTMLElement("audio")}} 元素
- {{HTMLElement("video")}} 元素
- MDN 学习区中的 [Web 性能](/zh-CN/docs/Learn_web_development/Extensions/Performance)
- MDN Web 性能指南中的[懒加载](/zh-CN/docs/Web/Performance/Guides/Lazy_loading)

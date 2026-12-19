---
title: HTMLMediaElement：preload 属性
short-title: preload
slug: Web/API/HTMLMediaElement/preload
l10n:
  sourceCommit: 702cd9e4d2834e13aea345943efc8d0c03d92ec9
---

{{APIRef("HTML DOM")}}

{{domxref("HTMLMediaElement")}} 接口的 **`preload`** 属性是一个字符串，向浏览器提示作者认为怎样做才能带来最佳的用户体验。

它反映 {{HTMLElement("audio")}} 元素和 {{HTMLElement("video")}} 元素的 `preload` 属性。

## 值

一个字符串。可能的值如下：

- `none`
  - : 表示不应预加载媒体。
- `metadata`
  - : 表示只获取媒体的元数据（例如时长）。
- `auto`
  - : 表示可以下载整个媒体文件，即使用户预计不会使用它。
- _空字符串_
  - : `auto` 值的同义词。

## 示例

```html
<video
  id="el"
  controls
  src="https://example.com/media.mp4"
  poster="https://example.com/media.jpg"
  width="800"
  height="600"
  preload="metadata">
  抱歉，你的浏览器不支持嵌入式视频，但别担心，你可以
  <a href="https://example.com/media.mp4" download="media.mp4">下载它</a>
  并使用你喜欢的视频播放器观看视频！
</video>
```

```js
const el = document.getElementById("el");
console.log(el.preload); // 输出："metadata"
```

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

---
title: HTMLMediaElement：captureStream() 方法
short-title: captureStream()
slug: Web/API/HTMLMediaElement/captureStream
l10n:
  sourceCommit: eccbe7d0f6b2f5ddd9b40f91324f4da394d1f1a0
---

{{APIRef("Media Capture and Streams")}}

{{domxref("HTMLMediaElement")}} 接口的 **`captureStream()`** 方法返回一个 {{domxref('MediaStream')}} 对象，该对象以实时流的形式捕获媒体元素中正在渲染的内容。

例如，这可以用作 [WebRTC](/zh-CN/docs/Web/API/WebRTC_API) {{domxref("RTCPeerConnection")}} 的源。

## 语法

```js-nolint
captureStream()
```

### 参数

无。

### 返回值

一个 {{domxref('MediaStream')}} 对象，可作为其他媒体处理代码的音频和/或视频数据源，也可用作 [WebRTC](/zh-CN/docs/Glossary/WebRTC) 的源。

## 示例

### 基本用法

在本示例中，设置了一个事件处理器，使得点击按钮时开始将 ID 为 `"playback"` 的媒体元素的内容捕获到 {{domxref("MediaStream")}} 中。随后，该流可用于其他用途，例如在视频通话期间通过 WebRTC 流与他人分享预先录制的视频。

```js
document.querySelector(".playAndRecord").addEventListener("click", () => {
  const playbackElement = document.getElementById("playback");
  const captureStream = playbackElement.captureStream();
  playbackElement.play();
});
```

有关更详细、更复杂的示例和说明，请参见[录制媒体元素](/zh-CN/docs/Web/API/MediaStream_Recording_API/Recording_a_media_element)。

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 参见

- [录制媒体元素](/zh-CN/docs/Web/API/MediaStream_Recording_API/Recording_a_media_element)
- [MediaStream Recording API](/zh-CN/docs/Web/API/MediaStream_Recording_API)
- {{domxref("HTMLCanvasElement.captureStream()")}}
- {{domxref("MediaStream")}}
- [WebRTC API](/zh-CN/docs/Web/API/WebRTC_API)

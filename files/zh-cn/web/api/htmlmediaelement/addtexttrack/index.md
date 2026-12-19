---
title: HTMLMediaElement：addTextTrack() 方法
short-title: addTextTrack()
slug: Web/API/HTMLMediaElement/addTextTrack
l10n:
  sourceCommit: 5b20f5f4265f988f80f513db0e4b35c7e0cd70dc
---

{{APIRef("HTML DOM")}}

{{domxref("HTMLMediaElement")}} 接口的 **`addTextTrack()`** 方法会创建一个新的 {{domxref("TextTrack")}} 对象，并将其添加到媒体元素中。它会在该媒体元素的 {{domxref("HTMLMediaElement/textTracks", "textTracks")}} 上触发 {{domxref("TextTrackList/addtrack_event", "addtrack")}} 事件。此方法不能用于 {{domxref("TextTrackList")}} 接口，只能用于 {{domxref("HTMLMediaElement")}}。

## 语法

```js-nolint
addTextTrack(kind)
addTextTrack(kind, label)
addTextTrack(kind, label, language)
```

### 参数

- `kind`
  - : 一个字符串，表示 {{domxref("TextTrack.kind")}} 属性（`subtitles`、`captions`、`descriptions`、`chapters` 或 `metadata`）。
- `label`
  - : 一个字符串，表示 {{domxref("TextTrack.label")}} 属性。
- `language`
  - : 一个字符串，表示 {{domxref("TextTrack.language")}} 属性。

### 返回值

新创建的 {{domxref("TextTrack")}} 对象。

### 异常

无。

## 示例

此示例添加一个新的 {{domxref("TextTrack")}}，其 `kind` 设置为 `"subtitles"`，并向其中添加一个新的 {{domxref("VTTCue")}}。

```js
const video = document.querySelector("video");
const newTrack = video.addTextTrack("subtitles");
newTrack.addCue(new VTTCue(3, 6, "Hello world!"));
console.log(newTrack.cues[0].text);
// "Hello world!"
```

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 参见

- {{domxref("TextTrack")}}
- [WebVTT API](/zh-CN/docs/Web/API/WebVTT_API)
- [Web 媒体技术](/zh-CN/docs/Web/Media)
- 学习：[视频和音频内容](/zh-CN/docs/Learn_web_development/Core/Structuring_content/HTML_video_and_audio)
- [使用 Web Audio API](/zh-CN/docs/Web/API/Web_Audio_API/Using_Web_Audio_API)

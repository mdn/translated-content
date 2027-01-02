---
title: HTMLVideoElement：getVideoPlaybackQuality() 方法
short-title: getVideoPlaybackQuality()
slug: Web/API/HTMLVideoElement/getVideoPlaybackQuality
l10n:
  sourceCommit: 595cba0e07c70eda7f08a12890e00ea0281933d3
---

{{APIRef("HTML DOM")}}

**{{domxref("HTMLVideoElement")}}** 的 **`getVideoPlaybackQuality()`** 方法会创建并返回一个包含已丢失帧数等指标的 {{domxref("VideoPlaybackQuality")}} 对象。

返回的数据可用于评估视频流的质量。

## 语法

```js-nolint
getVideoPlaybackQuality()
```

### 参数

无。

### 返回值

一个 {{domxref("VideoPlaybackQuality")}} 对象，提供有关视频元素当前播放质量的信息。

## 示例

这个示例会更新某个元素，以显示播放到目前为止累计的视频帧总数。该值包含任何丢弃或损坏的帧，因此与“已播放的帧总数”并不相同。

```js
const videoElem = document.getElementById("my_vid");
const counterElem = document.getElementById("counter");
const quality = videoElem.getVideoPlaybackQuality();

counterElem.innerText = quality.totalVideoFrames;
```

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 参见

- {{HTMLElement("video")}} 元素
- {{domxref("VideoPlaybackQuality")}} 接口。

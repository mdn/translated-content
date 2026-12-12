---
title: HTMLMediaElement：fastSeek() 方法
short-title: fastSeek()
slug: Web/API/HTMLMediaElement/fastSeek
l10n:
  sourceCommit: d16706e4e930c57161d473287374a9286c663147
---

{{APIRef("HTML DOM")}}

**`HTMLMediaElement.fastSeek()`** 方法会以牺牲精度为代价，快速将媒体定位到新的时间点。

> [!NOTE]
> 如果需要精确定位，应改为设置 [`HTMLMediaElement.currentTime`](/zh-CN/docs/Web/API/HTMLMediaElement/currentTime)。

## 语法

```js-nolint
fastSeek(time)
```

### 参数

- `time`
  - : 一个双精度浮点数。

### 返回值

无（{{jsxref("undefined")}}）。

## 示例

此示例快速定位到视频元素的第 20 秒位置。

```js
let myVideo = document.getElementById("myVideoElement");

myVideo.fastSeek(20);
```

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 参见

- [HTMLMediaElement.currentTime](/zh-CN/docs/Web/API/HTMLMediaElement/currentTime)：在无需牺牲精度的情况下定位

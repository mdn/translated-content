---
title: HTMLVideoElement：cancelVideoFrameCallback() 方法
short-title: cancelVideoFrameCallback()
slug: Web/API/HTMLVideoElement/cancelVideoFrameCallback
l10n:
  sourceCommit: 3cbd2b2b2eb0be9425949c20ca5d398645f7c0e9
---

{{APIRef("HTML DOM")}}

{{domxref("HTMLVideoElement")}} 接口的 **`cancelVideoFrameCallback()`** 方法会取消先前注册的视频帧回调。

## 语法

```js-nolint
cancelVideoFrameCallback(id)
```

### 参数

- `id`
  - : 一个数字，表示你想要取消的视频帧回调的 ID。该值为对应的 {{DOMxRef("HTMLVideoElement.requestVideoFrameCallback")}} 调用返回的值。

### 返回值

无（{{jsxref("undefined")}}）。

## 示例

### 取消视频帧回调

这个示例演示如何使用 `cancelVideoFrameCallback()` 取消先前注册的视频帧回调。

```js
let videoCallbackId = null;

function updateCanvas(now, metadata) {
  // 对帧进行一些处理

  // …

  // 重新注册回调，使其在下一帧运行
  // 每次迭代都必须更新 videoCallbackId
  // 这样才能成功取消回调
  videoCallbackId = video.requestVideoFrameCallback(updateCanvas);
}

// 首次注册回调，使其在第一帧运行
videoCallbackId = video.requestVideoFrameCallback(updateCanvas);

// …

// 使用最新的 videoCallbackId 取消视频帧回调
if (videoCallbackId !== null) {
  video.cancelVideoFrameCallback(videoCallbackId);
}
```

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 参见

- {{HTMLElement("video")}} 元素
- {{DOMxRef("HTMLVideoElement.requestVideoFrameCallback()")}}
- developer.chrome.com 上的[使用 `requestVideoFrameCallback()` 对视频进行高效的逐帧操作](https://web.developers.google.cn/articles/requestvideoframecallback-rvfc)（2023）

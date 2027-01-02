---
title: HTMLMediaElement：remote 属性
short-title: remote
slug: Web/API/HTMLMediaElement/remote
l10n:
  sourceCommit: 0b6bfb8a3a03de5956dd1cec4b47e5e37078149d
---

{{APIRef("Remote Playback API")}}

{{domxref("HTMLMediaElement")}} 接口的 **`remote`** 只读属性返回与该媒体元素关联的 {{domxref("RemotePlayback")}} 对象。`RemotePlayback` 对象可用于控制播放该媒体的远程设备。

## 值

一个与该媒体元素关联的 {{domxref("RemotePlayback")}} 对象。

## 示例

```js
const el = document.createElement("audio");
const remotePlayback = el.remote;

remotePlayback.watchAvailability((availability) => {
  // 在可用性发生变化时执行某些操作
});
```

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

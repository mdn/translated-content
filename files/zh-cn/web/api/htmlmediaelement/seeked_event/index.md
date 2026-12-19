---
title: HTMLMediaElement：seeked 事件
short-title: seeked
slug: Web/API/HTMLMediaElement/seeked_event
l10n:
  sourceCommit: 500a87094bd8ca5e41a6dab23f733867b9c9570e
---

{{APIRef("HTMLMediaElement")}}

当跳转操作完成、当前播放位置已改变，且布尔值属性 `seeking` 变为 `false` 时，会触发 `seeked` 事件。

此事件不可取消且不会冒泡。

## 语法

在 {{domxref("EventTarget/addEventListener", "addEventListener()")}} 中使用该事件名称：

```js-nolint
addEventListener("seeked", (event) => { })
```

或者，将其赋值给接口的[事件处理器属性](/zh-CN/docs/Web/API/Document_Object_Model/Events#使用_onevent_属性)：

```js-nolint
onseeked = (event) => { }
```

## 事件类型

一个通用的 {{domxref("Event")}}。

## 示例

这些示例为 HTMLMediaElement 的 `seeked` 事件添加事件监听器，并在该事件处理器响应事件触发后输出一条消息。

使用 `addEventListener()`：

```js
const video = document.querySelector("video");

video.addEventListener("seeked", (event) => {
  console.log("视频已找到它要找的播放位置。");
});
```

使用 `onseeked` 事件处理器属性（但请注意，如果有其他通过 `onseeked` 添加的事件监听器的话，这会替换掉它们）：

```js
const video = document.querySelector("video");

video.onseeked = (event) => {
  console.log("视频已找到它要找的播放位置。");
};
```

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 相关事件

- HTMLMediaElement 的 {{domxref("HTMLMediaElement.playing_event", 'playing')}} 事件
- HTMLMediaElement 的 {{domxref("HTMLMediaElement.waiting_event", 'waiting')}} 事件
- HTMLMediaElement 的 {{domxref("HTMLMediaElement.seeking_event", 'seeking')}} 事件
- HTMLMediaElement 的 {{domxref("HTMLMediaElement.ended_event", 'ended')}} 事件
- HTMLMediaElement 的 {{domxref("HTMLMediaElement.loadedmetadata_event", 'loadedmetadata')}} 事件
- HTMLMediaElement 的 {{domxref("HTMLMediaElement.loadeddata_event", 'loadeddata')}} 事件
- HTMLMediaElement 的 {{domxref("HTMLMediaElement.canplay_event", 'canplay')}} 事件
- HTMLMediaElement 的 {{domxref("HTMLMediaElement.canplaythrough_event", 'canplaythrough')}} 事件
- HTMLMediaElement 的 {{domxref("HTMLMediaElement.durationchange_event", 'durationchange')}} 事件
- HTMLMediaElement 的 {{domxref("HTMLMediaElement.timeupdate_event", 'timeupdate')}} 事件
- HTMLMediaElement 的 {{domxref("HTMLMediaElement.play_event", 'play')}} 事件
- HTMLMediaElement 的 {{domxref("HTMLMediaElement.pause_event", 'pause')}} 事件
- HTMLMediaElement 的 {{domxref("HTMLMediaElement.ratechange_event", 'ratechange')}} 事件
- HTMLMediaElement 的 {{domxref("HTMLMediaElement.volumechange_event", 'volumechange')}} 事件
- HTMLMediaElement 的 {{domxref("HTMLMediaElement.suspend_event", 'suspend')}} 事件
- HTMLMediaElement 的 {{domxref("HTMLMediaElement.emptied_event", 'emptied')}} 事件
- HTMLMediaElement 的 {{domxref("HTMLMediaElement.stalled_event", 'stalled')}} 事件

## 参见

- {{domxref("HTMLAudioElement")}}
- {{domxref("HTMLVideoElement")}}
- {{HTMLElement("audio")}}
- {{HTMLElement("video")}}

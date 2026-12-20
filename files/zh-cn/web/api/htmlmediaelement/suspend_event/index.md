---
title: HTMLMediaElement：suspend 事件
short-title: suspend
slug: Web/API/HTMLMediaElement/suspend_event
l10n:
  sourceCommit: 500a87094bd8ca5e41a6dab23f733867b9c9570e
---

{{APIRef("HTMLMediaElement")}}

当用户代理有意不获取媒体数据时，会触发 `suspend` 事件，此时 {{domxref("HTMLMediaElement.networkState")}} 会被设置为 `HTMLMediaElement.NETWORK_IDLE`。这可能发生在没有更多数据需要加载，或没必要加载的情况下；例如，浏览器可能决定只提前缓冲视频 5 分钟的内容，此时会暂停加载，直到用户观看该视频的更多内容为止。

此事件不可取消且不会冒泡。

## 语法

在 {{domxref("EventTarget/addEventListener", "addEventListener()")}} 中使用该事件名称：

```js-nolint
addEventListener("suspend", (event) => { })
```

或者，将其赋值给接口的[事件处理器属性](/zh-CN/docs/Web/API/Document_Object_Model/Events#使用_onevent_属性)：

```js-nolint
onsuspend = (event) => { }
```

## 事件类型

一个通用的 {{domxref("Event")}}。

## 示例

这些示例为 HTMLMediaElement 的 `suspend` 事件添加事件监听器，并在该事件处理器响应事件触发后输出一条消息。

使用 `addEventListener()`：

```js
const video = document.querySelector("video");

video.addEventListener("suspend", (event) => {
  console.log("数据加载已暂停。");
});
```

使用 `onsuspend` 事件处理器属性（但请注意，如果有其他通过 `onsuspend` 添加的事件监听器的话，这会替换掉它们）：

```js
const video = document.querySelector("video");

video.onsuspend = (event) => {
  console.log("数据加载已暂停。");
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
- HTMLMediaElement 的 {{domxref("HTMLMediaElement.seeked_event", 'seeked')}} 事件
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
- HTMLMediaElement 的 {{domxref("HTMLMediaElement.emptied_event", 'emptied')}} 事件
- HTMLMediaElement 的 {{domxref("HTMLMediaElement.stalled_event", 'stalled')}} 事件

## 参见

- {{domxref("HTMLAudioElement")}}
- {{domxref("HTMLVideoElement")}}
- {{HTMLElement("audio")}}
- {{HTMLElement("video")}}
- [Web Audio API](/zh-CN/docs/Web/API/Web_Audio_API)

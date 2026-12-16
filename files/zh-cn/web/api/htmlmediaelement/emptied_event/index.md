---
title: HTMLMediaElement：emptied 事件
short-title: emptied
slug: Web/API/HTMLMediaElement/emptied_event
l10n:
  sourceCommit: 500a87094bd8ca5e41a6dab23f733867b9c9570e
---

{{APIRef("HTMLMediaElement")}}

`emptied` 事件会在媒体变为空时触发；例如，如果媒体已经加载（或部分加载），随后调用了 `load()` 方法重新加载它，就会发送该事件。

该事件不可取消，且不会冒泡。

## 语法

在 {{domxref("EventTarget/addEventListener", "addEventListener()")}} 中使用该事件名称：

```js-nolint
addEventListener("emptied", (event) => { })
```

或者，将其赋值给接口[事件处理器属性](/zh-CN/docs/Web/API/Document_Object_Model/Events#使用_onevent_属性)：

```js-nolint
onemptied = (event) => { }
```

## 事件类型

一个通用的 {{domxref("Event")}}。

## 示例

以下示例为 HTMLMediaElement 的 `emptied` 事件添加事件监听器，然后在该事件处理器对事件触发做出反应时发送一条消息。

使用 `addEventListener()`：

```js
const video = document.querySelector("video");

video.addEventListener("emptied", (event) => {
  console.log("糟糕，媒体为空。你是不是调用了 load()？");
});
```

使用 `onemptied` 事件处理器属性（请注意，这会替换通过 `onemptied` 添加的其他事件监听器，如果有的话）：

```js
const video = document.querySelector("video");

video.onemptied = (event) => {
  console.log("糟糕，媒体为空。你是不是调用了 load()？");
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
- HTMLMediaElement 的 {{domxref("HTMLMediaElement.suspend_event", 'suspend')}} 事件
- HTMLMediaElement 的 {{domxref("HTMLMediaElement.stalled_event", 'stalled')}} 事件

## 参见

- {{domxref("HTMLAudioElement")}}
- {{domxref("HTMLVideoElement")}}
- {{HTMLElement("audio")}}
- {{HTMLElement("video")}}

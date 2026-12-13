---
title: HTMLMediaElement：played 属性
short-title: played
slug: Web/API/HTMLMediaElement/played
l10n:
  sourceCommit: 2e84c228bf55def31fcd3ac3a0227b5faed99657
---

{{APIRef("HTML DOM")}}

{{domxref("HTMLMediaElement")}} 接口的 **`played`** 只读属性用于指示该资源（即 {{htmlelement("audio")}} 或 {{htmlelement("video")}} 媒体文件）已经播放过的时间范围。它返回一个新的 {{domxref("TimeRanges")}} 对象，其中包含在读取该属性时浏览器已播放过的媒体源范围（若存在）。

## 值

一个 {{domxref("TimeRanges")}} 对象，表示已播放的时间范围。

## 示例

```js
const media = document.querySelector("audio");
const playedTimeRanges = media.played;
let timePlayed = 0;
// 计算该媒体已播放的总时长
for (let i = 0; i < playedTimeRanges.length; i++) {
  timePlayed += playedTimeRanges.end(i) - playedTimeRanges.start(i);
}
console.log(`该媒体累计播放了 ${timePlayed} 秒。`);
```

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 参见

- {{domxref("HTMLMediaElement.seeked_event", "seeked")}} 事件
- {{domxref("HTMLMediaElement.progress_event", "progress")}} 事件
- {{domxref("HTMLMediaElement.seekable")}}
- {{domxref("HTMLMediaElement.buffered")}}
- {{domxref("HTMLVideoElement")}}
- {{domxref("HTMLAudioElement")}}

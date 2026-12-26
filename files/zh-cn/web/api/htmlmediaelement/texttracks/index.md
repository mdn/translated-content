---
title: HTMLMediaElement：textTracks 属性
short-title: textTracks
slug: Web/API/HTMLMediaElement/textTracks
l10n:
  sourceCommit: 202a07cba14516ebf29c303a4cd17c52f40b8bbf
---

{{APIRef("HTML DOM")}}

{{DOMxRef("HTMLMediaElement")}} 对象上的只读属性 **`textTracks`** 返回一个 {{DOMxRef("TextTrackList")}} 对象，它会列出代表该媒体元素文本轨道的所有 {{DOMxRef("TextTrack")}} 对象，顺序与文本轨道列表中的顺序相同。

你可以使用 `addtrack` 和 `removetrack` 事件来检测何时向 [`<audio>`](/zh-CN/docs/Web/HTML/Reference/Elements/audio) 或 [`<video>`](/zh-CN/docs/Web/HTML/Reference/Elements/video) 元素添加轨道或从中移除轨道。不过，这些事件并不会直接发送给媒体元素本身，而是发送给 [`HTMLMediaElement`](/zh-CN/docs/Web/API/HTMLMediaElement) 中与添加到元素的轨道类型相对应的轨道列表对象。

返回的列表是*实时的*；也就是说，随着轨道在媒体元素中被添加或移除，列表的内容会动态变化。一旦你引用该列表，就可以监视它的变化，以检测何时添加了新的文本轨道或移除了已有的文本轨道。

要详细了解如何监视媒体元素轨道列表的变化，请参阅 [TextTrackList 事件](/zh-CN/docs/Web/API/TextTrackList#events)。

## 值

一个 {{DOMxRef("TextTrackList")}} 对象，表示该媒体元素包含的文本轨道列表。可以通过 `textTracks[n]` 获取对象文本轨道列表中的第 n 条文本轨道，或使用 [`textTracks.getTrackById()`](/zh-CN/docs/Web/API/TextTrackList/getTrackById) 方法访问轨道列表。

每条轨道由一个 {{DOMxRef("TextTrack")}} 对象表示，该对象提供有关轨道的信息。

## 示例

我们从一个包含若干 [`<track>`](/zh-CN/docs/Web/HTML/Reference/Elements/track) 子元素的 [`<video>`](/zh-CN/docs/Web/HTML/Reference/Elements/video) 开始。

```html
<video controls>
  <source src="/shared-assets/videos/sintel-short.webm" type="video/webm" />
  <source src="/shared-assets/videos/sintel-short.mp4" type="video/mp4" />
  <track
    kind="subtitles"
    src="/shared-assets/misc/sintel-en.vtt"
    srclang="en"
    label="English" />
  <track
    kind="subtitles"
    src="/shared-assets/misc/sintel-de.vtt"
    srclang="de"
    label="Deutsch" />
  <track
    kind="subtitles"
    src="/shared-assets/misc/sintel-es.vtt"
    srclang="es"
    label="Español" />
</video>
```

`HTMLMediaElement.textTracks` 返回一个可以迭代的 `TextTrackList`。这里我们将全部三条轨道设置为同时显示。

```js
const tracks = document.querySelector("video").textTracks;

for (const track of tracks) {
  track.mode = "showing";
}
```

{{EmbedLiveSample("示例", "100%", 350)}}

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 参见

- {{domxref("HTMLMediaElement")}}：用于定义 `HTMLMediaElement.textTracks` 属性的接口
- {{HTMLElement("audio")}}、{{HTMLElement("video")}}
- {{DOMxRef("AudioTrack")}}、{{DOMxRef("AudioTrackList")}}
- {{DOMxRef("VideoTrack")}}、{{DOMxRef("VideoTrackList")}}
- [`addtrack`](/zh-CN/docs/Web/API/VideoTrackList/addtrack_event),
  [`change`](/zh-CN/docs/Web/API/VideoTrackList/change_event),
  [`removetrack`](/zh-CN/docs/Web/API/VideoTrackList/removetrack_event)：AudioTrackList 事件
- [`addtrack`](/zh-CN/docs/Web/API/VideoTrackList/addtrack_event),
  [`change`](/zh-CN/docs/Web/API/VideoTrackList/change_event),
  [`removetrack`](/zh-CN/docs/Web/API/VideoTrackList/removetrack_event)：VideoTrackList 事件

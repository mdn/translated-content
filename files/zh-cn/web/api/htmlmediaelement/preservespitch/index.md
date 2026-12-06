---
title: HTMLMediaElement：preservesPitch 属性
short-title: preservesPitch
slug: Web/API/HTMLMediaElement/preservesPitch
l10n:
  sourceCommit: 27bceead8e9b1fe9c92df0fa5e418f81bd5b9fdf
---

{{APIRef("HTML DOM")}}

**`HTMLMediaElement.preservesPitch`** 属性决定浏览器是否应调整音频的音调，以补偿设置 {{domxref("HTMLMediaElement.playbackRate")}} 所带来的播放速率变化。

## 值

一个布尔值，默认为 `true`。

## 示例

### 设置 preservesPitch 属性

本示例包含一个 {{HTMLElement("audio")}} 元素、一个用于调整播放速率的范围控件，以及一个用于设置 `preservesPitch` 的复选框。

试着播放音频，然后调整播放速率，再启用和禁用该复选框。

```html
<audio
  controls
  src="https://mdn.github.io/webaudio-examples/audio-basics/outfoxing.mp3"></audio>

<div>
  <label for="rate">调整播放速率：</label>
  <input id="rate" type="range" min="0.25" max="3" step="0.05" value="1" />
</div>

<div>
  <label for="pitch">保持音调：</label>
  <input type="checkbox" id="pitch" name="pitch" checked />
</div>
```

```css hidden
div {
  margin: 0.5rem 0;
}
```

```js
const audio = document.querySelector("audio");
document.getElementById("rate").addEventListener("change", (e) => {
  audio.playbackRate = e.target.value;
});
document.getElementById("pitch").addEventListener("change", (e) => {
  audio.preservesPitch = e.target.checked;
});
```

{{EmbedLiveSample("设置 preservesPitch 属性")}}

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 参见

- {{domxref("HTMLMediaElement.playbackRate")}}
- [Web Audio playbackRate 解释](/zh-CN/docs/Web/Media/Guides/Audio_and_video_delivery/WebAudio_playbackRate_explained)

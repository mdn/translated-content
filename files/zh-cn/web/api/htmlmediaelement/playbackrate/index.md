---
title: HTMLMediaElement：playbackRate 属性
short-title: playbackRate
slug: Web/API/HTMLMediaElement/playbackRate
l10n:
  sourceCommit: ed9ebd794add41de1f2e759502b73e8650afe56b
---

{{APIRef("HTML DOM")}}

**`HTMLMediaElement.playbackRate`** 属性用于设置媒体播放的速率，可用于实现快进、慢放等用户控制。当前速率由正常播放速率乘以该值得到，因此 `1.0` 表示正常速度。

`playbackRate` 取负值时表示媒体应倒放，但目前支持尚不广泛（详见下文的[浏览器兼容性](#浏览器兼容性)）。

当快进或慢放超出有效范围时，音频会被静音（例如 Gecko 会在 `0.25` 到 `4.0` 之外将声音静音）。

默认情况下，音频的音高会被校正；你可以使用 {{domxref("HTMLMediaElement.preservesPitch")}} 属性来禁用音高校正。

## 值

一个 [`double`](https://en.wikipedia.org/wiki/Double-precision_floating-point_format)。`1.0` 为“正常速度”，小于 `1.0` 时播放变慢，大于 `1.0` 时播放变快。（**默认值：** `1.0`）

## 示例

```js
const obj = document.createElement("video");
console.log(obj.playbackRate); // 预期输出：1
```

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 参见

- {{domxref("HTMLMediaElement")}}：用于定义 `HTMLMediaElement.playbackRate` 属性的接口
- 支持负 `playbackRate` 的浏览器 bug 报告：[Firefox](https://bugzil.la/1468019) 和 [Blink](https://crbug.com/40410591)（Chrome 等）
- Web 超文本应用技术工作组（WHATWG）[要求支持负 `playbackRate` 的 issue](https://github.com/whatwg/html/issues/3754)

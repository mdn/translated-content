---
title: HTMLMediaElement：ended 属性
short-title: ended
slug: Web/API/HTMLMediaElement/ended
l10n:
  sourceCommit: ae380dd2b211ab497e064d4074ff81e71cb91a00
---

{{APIRef("HTML DOM")}}

{{domxref("HTMLMediaElement")}} 接口的 **`ended`** 只读属性指示该媒体元素是否已结束播放。

## 值

一个布尔值，如果元素中包含的媒体
已播放完毕，则为 `true`。

如果媒体源是 {{domxref("MediaStream")}}，那么当该流的
{{domxref("MediaStream.active", "active")}} 属性值为 `false` 时，此值为 `true`。

## 示例

```js
const obj = document.createElement("video");
console.log(obj.ended); // false
```

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 参见

- {{domxref("HTMLMediaElement")}}：用于定义 `HTMLMediaElement.ended` 属性的接口
- {{domxref("MediaStream")}}
- {{domxref("MediaStream.active")}}

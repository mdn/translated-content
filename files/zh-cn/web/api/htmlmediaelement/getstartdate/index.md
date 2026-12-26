---
title: HTMLMediaElement：getStartDate() 方法
short-title: getStartDate()
slug: Web/API/HTMLMediaElement/getStartDate
l10n:
  sourceCommit: af9a8ff87cfa6563c9a082162ce4ed7ba0b204e1
---

{{APIRef("HTML DOM")}}

{{domxref("HTMLMediaElement")}} 接口的 **`getStartDate()`** 方法返回一个新的 {{jsxref("Date")}} 对象，表示媒体开头对应的真实世界日期和时间。

这对于锚定到真实世界时钟的媒体流很有用，例如在特定日期和时间开始的直播。对于不包含日期和时间信息的媒体，返回的 `Date` 对象的时间值为 {{jsxref("NaN")}}。

## 语法

```js-nolint
getStartDate()
```

### 参数

无。

### 返回值

一个 {{jsxref("Date")}} 对象，表示媒体的开始日期和时间。如果媒体不包含日期和时间信息，返回的 `Date` 对象的时间值将为 `NaN`。

## 描述

在内部，每个媒体元素都会跟踪一个开始日期，其初始值为 `NaN`（未设置）。一旦浏览器加载了足够的数据以读取媒体的元数据，它就会把开始日期设置为媒体开头对应的真实世界时间——前提是格式提供了该信息。如果格式未提供，开始日期将保持为 `NaN`。

对于确实指定了开始时间和日期的媒体（例如通过网页直播的电视直播），`getStartDate()` 会返回一个 `Date` 对象，对应媒体开始时的真实世界时间。这使媒体播放器控件能够显示绝对时间（例如「下午 2:30」），而不是相对于播放开始的时间（例如「3 小时 12 分钟」）。

在以下任一情况下，返回的 `Date` 的时间值将为 `NaN`（即成为一个[无效日期](/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Date)）：

- 尚未加载任何数据（{{domxref("HTMLMediaElement.readyState", "readyState")}} 为 `HAVE_NOTHING`），因此开始日期尚未设置。
- 媒体格式不包含日期和时间信息。

开始日期并不保证在 {{domxref("HTMLMediaElement/loadedmetadata_event", "loadedmetadata")}} 事件触发时就可立即获取。例如，[HLS](https://developer.apple.com/documentation/http-live-streaming) 流会在分片级别的 `#EXT-X-PROGRAM-DATE-TIME` 标签中携带日期，而此时这些标签可能尚未被读取。改为监听 {{domxref("HTMLMediaElement/loadeddata_event", "loadeddata")}} 事件在各种格式下都更可靠，因为到那时浏览器已加载了足够的数据来确定开始日期。

## 示例

### 显示直播流的开始日期

此示例获取直播流的开始日期——即广播开始时服务器嵌入到流中的真实世界日期和时间——并将其显示出来。它监听 {{domxref("HTMLMediaElement/loadeddata_event", "loadeddata")}} 事件，该事件在已加载足够的数据、开始日期可用后触发。

#### HTML

```html
<video src="livestream.m3u8" controls></video>
<output>开始日期：加载中…</output>
```

#### JavaScript

```js
const video = document.querySelector("video");
const display = document.querySelector("output");

video.addEventListener("loadeddata", () => {
  const startDate = video.getStartDate();

  if (isNaN(startDate.getTime())) {
    display.textContent = "开始日期：不可用";
  } else {
    display.textContent = `开始日期：${startDate.toLocaleString()}`;
  }
});
```

#### 结果

下面的输出显示了服务器提供的媒体开始日期。请注意，这一信息已编码在示例元数据 [stream.m3u8](https://github.com/mdn/dom-examples/blob/main/media/getstartdate/stream.m3u8) 中。

{{EmbedGHLiveSample("dom-examples/media/getstartdate/", '100%', 400)}}

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 参见

- {{domxref("HTMLMediaElement")}}
- {{domxref("HTMLMediaElement.currentTime")}}
- {{domxref("HTMLMediaElement.duration")}}

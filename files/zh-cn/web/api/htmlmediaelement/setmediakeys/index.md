---
title: HTMLMediaElement：setMediaKeys() 方法
short-title: setMediaKeys()
slug: Web/API/HTMLMediaElement/setMediaKeys
l10n:
  sourceCommit: e1e7e2ac2cb1e40293c32c24bc0667905e9a7a04
---

{{APIRef("HTML DOM")}}{{SecureContext_Header}}

{{domxref("HTMLMediaElement")}} 接口的 **`setMediaKeys()`** 方法用于设置播放媒体时解密媒体数据所用的 {{domxref("MediaKeys")}}。

它返回一个 {{jsxref("Promise")}}：如果成功设置新的密钥，promise 会兑现；如果无法设置密钥，则会拒绝。

## 语法

```js-nolint
setMediaKeys(mediaKeys)
```

### 参数

- `mediaKeys`
  - : 一个 {{domxref("MediaKeys")}} 对象，{{domxref("HTMLMediaElement")}} 可在播放期间用它解密媒体数据。

### 返回值

一个以 {{jsxref('undefined')}} 兑现的 {{jsxref("Promise")}}。

### 异常

返回的 promise 可能拒绝并抛出一个错误：

- `InvalidStateError` {{domxref("DOMException")}}
  - : 媒体密钥已处于附加过程中，或当前无法移除先前的密钥（例如，特定实现不允许在播放期间移除密钥）。
- {{domxref("QuotaExceededError")}}
  - : 传入的密钥已被另一个元素使用，或浏览器因其他原因无法将其用于此元素。
- `NotSupportedError` {{domxref("DOMException")}}
  - : 当前与媒体关联的媒体密钥无法解除关联，因为 CDM 或浏览器不支持此操作。

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

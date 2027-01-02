---
title: HTMLMediaElement：encrypted 事件
short-title: encrypted
slug: Web/API/HTMLMediaElement/encrypted_event
l10n:
  sourceCommit: 2f34ca590baf2d5447d42fc79002a70b9cb65e73
---

{{APIRef("Encrypted Media Extensions")}}

当在媒体中发现表明内容已加密的初始化数据时，就会触发 `encrypted` 事件。

该事件不可取消，且不会冒泡。

## 语法

在 {{domxref("EventTarget/addEventListener", "addEventListener()")}} 中使用该事件名称：

```js-nolint
addEventListener("encrypted", (event) => { })
```

或者，将其赋值给接口[事件处理器属性](/zh-CN/docs/Web/API/Document_Object_Model/Events#使用_onevent_属性)：

```js-nolint
onencrypted = (event) => { }
```

## 事件类型

一个 {{domxref("MediaEncryptedEvent")}}，继承自 {{domxref("Event")}}。

{{InheritanceDiagram("MediaEncryptedEvent")}}

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 参见

- {{domxref("HTMLAudioElement")}}
- {{domxref("HTMLVideoElement")}}
- {{HTMLElement("audio")}}
- {{HTMLElement("video")}}
- {{domxref("MediaEncryptedEvent")}}

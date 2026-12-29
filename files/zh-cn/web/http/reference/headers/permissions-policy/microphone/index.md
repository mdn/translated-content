---
title: "Permissions-Policy: microphone"
slug: Web/HTTP/Reference/Headers/Permissions-Policy/microphone
l10n:
  sourceCommit: ad5b5e31f81795d692e66dadb7818ba8b220ad15
---

{{SeeCompatTable}}

HTTP {{HTTPHeader("Permissions-Policy")}} 标头的 `microphone` 指令控制当前文档是否允许使用音频输入设备。

具体而言，如果定义的策略阻止使用此特性，则 {{domxref("MediaDevices.getUserMedia()")}} 调用将返回以 `NotAllowedError` 类型的 {{domxref("DOMException")}} 拒绝的 {{jsxref("Promise")}}。

## 语法

```http
Permissions-Policy: microphone=<allowlist>;
```

- `<allowlist>`
  - : 允许使用该特性的来源列表。有关更多详细信息，请参阅 [`Permissions-Policy` > 语法](/zh-CN/docs/Web/HTTP/Reference/Headers/Permissions-Policy#语法)。

## 默认策略

`microphone` 的默认允许列表为：`self`。

## 规范

{{Specifications}}

## 浏览器兼容性

{{Compat}}

## 参见

- {{HTTPHeader("Permissions-Policy")}} 标头
- [权限策略](/zh-CN/docs/Web/HTTP/Guides/Permissions_Policy)

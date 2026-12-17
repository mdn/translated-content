---
title: "Window: length プロパティ"
short-title: length
slug: Web/API/Window/length
l10n:
  sourceCommit: ae380dd2b211ab497e064d4074ff81e71cb91a00
---

{{APIRef("HTML DOM")}}

**`length`** は {{domxref("Window")}} インターフェイスの読み取り専用プロパティで、ウィンドウ内のフレーム（{{HTMLElement("frame")}} または {{HTMLElement("iframe")}} 要素）の数を返します。

## 値

数値です。

## 例

```js
if (window.length) {
  // サブフレームが含まれる文書
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

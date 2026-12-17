---
title: "Window: screen プロパティ"
short-title: screen
slug: Web/API/Window/screen
l10n:
  sourceCommit: ae380dd2b211ab497e064d4074ff81e71cb91a00
---

{{APIRef("CSSOM")}}

**`screen`** は {{domxref("Window")}} インターフェイスの読み取り専用プロパティで、ウィンドウに関連付けられた画面オブジェクトへの参照を返します。`screen` オブジェクトは {{DOMxRef("Screen")}} インターフェイスを実装しており、現在のウィンドウがレンダリングされている画面のプロパティを検査するための特別なオブジェクトです。

## 値

{{DOMxRef("Screen")}} オブジェクトです。

## 例

```js
if (screen.pixelDepth < 8) {
  // ページの減色バージョン
} else {
  // 通常のカラフルなページ
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

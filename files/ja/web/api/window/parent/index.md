---
title: "Window: parent プロパティ"
short-title: parent
slug: Web/API/Window/parent
l10n:
  sourceCommit: ae380dd2b211ab497e064d4074ff81e71cb91a00
---

{{APIRef("HTML DOM")}}

**`parent`** は {{domxref("Window")}} インターフェイスの読み取り専用プロパティで、現在のウィンドウまたはサブフレームの親への参照です。

ウィンドウが親を持たない場合、`parent` プロパティはそれ自身への参照になります。

ウィンドウが {{htmlelement("iframe")}}、{{htmlelement("object")}}、{{htmlelement("frame")}} の中に読み込まれる場合、その親ウィンドウはウィンドウを埋め込んだ要素が存在するウィンドウです。

## 値

`Window` オブジェクトまたは {{htmlelement("iframe")}} オブジェクトです。

## 例

```js
if (window.parent !== window.top) {
  // 1 段より深い階層
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("window.frameElement")}} - `window` が埋め込まれた（`<iframe>` 要素などの）特定の要素を返す
- {{domxref("window.top")}} - 最上位ウィンドウへの参照を返す

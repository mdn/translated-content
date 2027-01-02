---
title: "Screen: pixelDepth プロパティ"
short-title: pixelDepth
slug: Web/API/Screen/pixelDepth
l10n:
  sourceCommit: ae380dd2b211ab497e064d4074ff81e71cb91a00
---

{{APIRef("CSSOM view API")}}

**`pixelDepth`** は {{domxref("Screen")}} インターフェイスの読み取り専用プロパティで、画面のビット深度を返します。CSSOM により、互換性の理由から `24` を返す実装もあります。そうでないものについては、[ブラウザーの互換性](#ブラウザーの互換性)の節を参照してください。

## 値

数値です。

## 例

```js
// ビット深度が十分でない場合、
// より簡単な色を選択します。
document.style.color = window.screen.pixelDepth > 8 ? "#FAEBD7" : "white";
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{DOMxRef("Screen.colorDepth")}}

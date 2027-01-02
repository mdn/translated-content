---
title: "HTMLTableElement: frame プロパティ"
short-title: frame
slug: Web/API/HTMLTableElement/frame
l10n:
  sourceCommit: ca6052779ddca9f6d99665f12c39aa2d85d85733
---

{{APIRef("HTML DOM")}}

{{domxref("HTMLTableElement")}} インターフェイスの **`frame`** プロパティは、文字列で表の外部の境界のうちどれを描画するかを示します。

## 値

以下のいずれかです。

- `void`
  - : どの辺も描画しません。これがデフォルト値です。
- `"above"`
  - : 上端の辺
- `"below"`
  - : 下端の辺
- `"hsides"`
  - : 上下の辺のみ
- `"vsides"`
  - : 左右の辺のみ
- `"lhs"`
  - : 左側の辺のみ
- `"rhs"`
  - : 右側の辺のみ
- `"box"`
  - : 4 つすべての辺
- `"border"`
  - : 4 つすべての辺

## 例

```js
// TableA の枠を 'border' に設定
const t = document.getElementById("TableA");
t.frame = "border";
t.border = "2px";
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

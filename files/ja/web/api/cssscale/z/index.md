---
title: "CSSScale: z プロパティ"
short-title: z
slug: Web/API/CSSScale/z
l10n:
  sourceCommit: dd7010ad7ca5647b43f68b66578835b974bf4e70
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`z`** は {{domxref("CSSScale")}} インターフェイスのプロパティで、拡大縮小ベクトルの z 成分を表します。
正の値では要素が閲覧者に向かって移動し、負の値では遠ざかります。

この値が存在する場合、座標変換は三次元座標変換となり、`is2D` プロパティは `false` に設定されます。

## 値

{{domxref("CSSNumericValue")}} です。
数値に設定でき、その場合は `unit: "number"` の {{domxref("CSSUnitValue")}} にラップされます。

## 例

未作成。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

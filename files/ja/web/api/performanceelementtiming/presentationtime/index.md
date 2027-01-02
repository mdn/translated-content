---
title: "PerformanceElementTiming: presentationTime プロパティ"
short-title: presentationTime
slug: Web/API/PerformanceElementTiming/presentationTime
l10n:
  sourceCommit: 4d218f9fdff30e8e01a26402b9f9615c9527ccf6
---

{{APIRef("Performance API")}}{{SeeCompatTable}}

**`presentationTime`** は {{domxref("PerformanceElementTiming")}} インターフェイスの読み取り専用プロパティで、要素が実際に画面に描画された時刻を示す {{domxref("DOMHighResTimeStamp","timestamp")}} を返します。

`presentationTime` は null になる可能性があります。基礎となるタイムスタンプは実装定義であるため、値を設定しないブラウザーは代わりに `null` を返します。
{{domxref("PerformanceElementTiming.paintTime")}} は実装間で常に同じ方法で設定されるため、ブラウザー間で比較できるメトリクスに使用する場合は、より信頼性の高い値です。

## 値

値が公開されない場合は、{{domxref("DOMHighResTimeStamp")}} または {{jsxref("null")}} です。

## 例

ペイントタイミングと表示タイミングを個別に観測する方法については、[ペイントタイミングと表示タイミングを個別に観測する](/ja/docs/Web/API/PerformanceElementTiming#ペイントタイミングと表示タイミングを個別に観測する)を参照してください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("PerformanceElementTiming.paintTime")}}

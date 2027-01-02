---
title: "PerformanceElementTiming: paintTime プロパティ"
short-title: paintTime
slug: Web/API/PerformanceElementTiming/paintTime
l10n:
  sourceCommit: 3d7c7d4e151ff1b578bef4eff10c201b761a9d7d
---

{{APIRef("Performance API")}}{{SeeCompatTable}}

**`paintTime`** は {{domxref("PerformanceElementTiming")}} インターフェイスの読み取り専用プロパティで、レンダリングフェーズが終了し、ペイントフェーズが開始した時刻を示す {{domxref("DOMHighResTimeStamp","timestamp")}} を返します。

`paintTime` は概ね相互運用性があります。値は実装ごとに同じである必要があります。

## 値

{{domxref("DOMHighResTimeStamp")}} です。

## 例

ペイントタイミングと表示タイミングを個別に観測する方法については、[ペイントタイミングと表示タイミングを個別に観測する](/ja/docs/Web/API/PerformanceElementTiming#ペイントタイミングと表示タイミングを個別に観測する)を参照してください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("PerformanceElementTiming.presentationTime")}}

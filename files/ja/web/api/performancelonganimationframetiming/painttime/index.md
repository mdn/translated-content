---
title: "PerformanceLongAnimationFrameTiming: paintTime プロパティ"
short-title: paintTime
slug: Web/API/PerformanceLongAnimationFrameTiming/paintTime
l10n:
  sourceCommit: 3d7c7d4e151ff1b578bef4eff10c201b761a9d7d
---

{{APIRef("Performance API")}}{{SeeCompatTable}}

**`paintTime`** は {{domxref("PerformanceLongAnimationFrameTiming")}} インターフェイスの読み取り専用プロパティで、レンダリングフェーズが終了し、アニメーションフレームが開始した時刻を示す {{domxref("DOMHighResTimeStamp","timestamp")}} を返します。

`paintTime` は概ね相互運用性があります。値は実装ごとに同じである必要があります。

## 値

{{domxref("DOMHighResTimeStamp")}} です。

## 例

長時間アニメーションフレーム API に関連する例については、[長時間アニメーションフレームのタイミング](/ja/docs/Web/API/Performance_API/Long_animation_frame_timing#例)を参照してください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("PerformanceLongAnimationFrameTiming.presentationTime")}}

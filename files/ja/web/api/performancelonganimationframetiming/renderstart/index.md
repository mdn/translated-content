---
title: "PerformanceLongAnimationFrameTiming: renderStart プロパティ"
short-title: renderStart
slug: Web/API/PerformanceLongAnimationFrameTiming/renderStart
l10n:
  sourceCommit: 1391eec245db45782d4c73572ce7b375cbe43989
---

{{SeeCompatTable}}{{APIRef("Performance API")}}

**`renderStart`** は {{domxref("PerformanceLongAnimationFrameTiming")}} インターフェイスの読み取り専用プロパティで、レンダリングサイクルの開始時刻を示す {{domxref("DOMHighResTimeStamp")}} を返します。レンダリングサイクルには、{{domxref("Window.requestAnimationFrame()")}} コールバック、スタイルとレイアウトの計算、{{domxref("ResizeObserver")}} コールバック、{{domxref("IntersectionObserver")}} コールバックが含まれます。

## 値

{{domxref("DOMHighResTimeStamp")}} です。

## 例

長時間アニメーションフレーム API に関連する例については、[長時間アニメーションフレームのタイミング](/ja/docs/Web/API/Performance_API/Long_animation_frame_timing#例)を参照してください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [長時間アニメーションフレームのタイミング](/ja/docs/Web/API/Performance_API/Long_animation_frame_timing)
- {{domxref("PerformanceScriptTiming")}}

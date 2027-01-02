---
title: "PerformanceScriptTiming: forcedStyleAndLayoutDuration プロパティ"
short-title: forcedStyleAndLayoutDuration
slug: Web/API/PerformanceScriptTiming/forcedStyleAndLayoutDuration
l10n:
  sourceCommit: 1391eec245db45782d4c73572ce7b375cbe43989
---

{{SeeCompatTable}}{{APIRef("Performance API")}}

**`forcedStyleAndLayoutDuration`** は {{domxref("PerformanceScriptTiming")}} インターフェイスの読み取り専用プロパティで、スクリプトが強制レイアウト／スタイルの処理に費やした合計時間をミリ秒で示す {{domxref("DOMHighResTimeStamp")}} を返します。この原因を理解するには、[レイアウトのスラッシングを回避](https://web.dev/articles/avoid-large-complex-layouts-and-layout-thrashing#avoid_layout_thrashing)を参照してください。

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
- {{domxref("PerformanceLongAnimationFrameTiming")}}

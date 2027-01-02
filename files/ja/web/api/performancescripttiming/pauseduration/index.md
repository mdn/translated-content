---
title: "PerformanceScriptTiming: pauseDuration プロパティ"
short-title: pauseDuration
slug: Web/API/PerformanceScriptTiming/pauseDuration
l10n:
  sourceCommit: 1391eec245db45782d4c73572ce7b375cbe43989
---

{{SeeCompatTable}}{{APIRef("Performance API")}}

**`pauseDuration`** は {{domxref("PerformanceScriptTiming")}} インターフェイスの読み取り専用プロパティで、スクリプトが同期操作による「実行停止」に費やした合計時間をミリ秒で示す {{domxref("DOMHighResTimeStamp")}} を返します（たとえば、{{domxref("Window.alert()")}} の呼び出しや同期的な {{domxref("XMLHttpRequest")}}）。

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

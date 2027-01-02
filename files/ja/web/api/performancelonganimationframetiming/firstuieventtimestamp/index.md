---
title: "PerformanceLongAnimationFrameTiming: firstUIEventTimestamp プロパティ"
short-title: firstUIEventTimestamp
slug: Web/API/PerformanceLongAnimationFrameTiming/firstUIEventTimestamp
l10n:
  sourceCommit: a396b67c90885e19659fbd770504c6335438fd3f
---

{{SeeCompatTable}}{{APIRef("Performance API")}}

**`firstUIEventTimestamp`** は {{domxref("PerformanceLongAnimationFrameTiming")}} インターフェイスの読み取り専用プロパティで、現在のアニメーションフレーム中に処理される最初の UI イベント（マウスイベントやキーボードイベントなど）の時刻を示す {{domxref("DOMHighResTimeStamp")}} を返します。イベントの発生から処理までの間に遅延があった場合、このタイムスタンプはこのアニメーションフレームの開始前になることがあります。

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

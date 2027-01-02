---
title: "PerformanceLongAnimationFrameTiming: scripts プロパティ"
short-title: scripts
slug: Web/API/PerformanceLongAnimationFrameTiming/scripts
l10n:
  sourceCommit: 1391eec245db45782d4c73572ce7b375cbe43989
---

{{SeeCompatTable}}{{APIRef("Performance API")}}

**`scripts`** は {{domxref("PerformanceLongAnimationFrameTiming")}} インターフェイスの読み取り専用プロパティで、{{domxref("PerformanceScriptTiming")}} オブジェクトの配列を返します。

スクリプト帰属の情報は、同一オリジンの `<iframe>` を含め、ページのメインスレッドで実行されるスクリプトに対してのみ提供されます。一方、オリジンをまたぐ `<iframe>`、[ウェブワーカー](/ja/docs/Web/API/Web_Workers_API)、[サービスワーカー](/ja/docs/Web/API/Service_Worker_API)、[拡張機能](/ja/docs/Mozilla/Add-ons/WebExtensions)のコードは、長時間アニメーションフレームの期間に影響を与える場合でも、そのフレームにおけるスクリプト帰属の情報を持ちません。

## 値

{{domxref("PerformanceScriptTiming")}} オブジェクトの配列です。

## 例

長時間アニメーションフレーム API に関連する例については、[長時間アニメーションフレームのタイミング](/ja/docs/Web/API/Performance_API/Long_animation_frame_timing#例)を参照してください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [長時間アニメーションフレームのタイミング](/ja/docs/Web/API/Performance_API/Long_animation_frame_timing)
- {{domxref("PerformanceScriptTiming")}}

---
title: "PerformanceScriptTiming: window プロパティ"
short-title: window
slug: Web/API/PerformanceScriptTiming/window
l10n:
  sourceCommit: 1391eec245db45782d4c73572ce7b375cbe43989
---

{{SeeCompatTable}}{{APIRef("Performance API")}}

**`window`** は {{domxref("PerformanceScriptTiming")}} インターフェイスの読み取り専用プロパティで、長時間アニメーションフレーム (LoAF) の原因となるスクリプトが実行されたコンテナー（つまり、最上位の文書または {{htmlelement("iframe")}}）の `window` を表す {{domxref("Window")}} オブジェクトへの参照を返します。

## 値

{{domxref("Window")}} オブジェクト、またはウィンドウがアクティブでなくなった場合は `null` です（オブジェクト参照は [`WeakRef`](/ja/docs/Web/JavaScript/Reference/Global_Objects/WeakRef)）。

## 例

長時間アニメーションフレーム API に関連する例については、[長時間アニメーションフレームのタイミング](/ja/docs/Web/API/Performance_API/Long_animation_frame_timing#例)を参照してください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [長時間アニメーションフレームのタイミング](/ja/docs/Web/API/Performance_API/Long_animation_frame_timing)
- {{domxref("PerformanceLongAnimationFrameTiming")}}

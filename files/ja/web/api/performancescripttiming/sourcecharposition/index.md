---
title: "PerformanceScriptTiming: sourceCharPosition プロパティ"
short-title: sourceCharPosition
slug: Web/API/PerformanceScriptTiming/sourceCharPosition
l10n:
  sourceCommit: 1391eec245db45782d4c73572ce7b375cbe43989
---

{{SeeCompatTable}}{{APIRef("Performance API")}}

**`sourceCharPosition`** は {{domxref("PerformanceScriptTiming")}} インターフェイスの読み取り専用プロパティで、長時間アニメーションフレーム (LoAF) が生まれた原因となったスクリプト機能の文字位置を表す数値を返します。

報告される関数の位置は、遅いサブ関数本体ではなく、スクリプトの「エントリーポイント」、つまりスタックの最上位になることに注意してください。詳しくは {{domxref("PerformanceScriptTiming.sourceFunctionName")}} を参照してください。

## 値

数値です。スクリプトの文字位置が見つからない場合は `-1` を返します。

## 例

長時間アニメーションフレーム API に関連する例については、[長時間アニメーションフレームのタイミング](/ja/docs/Web/API/Performance_API/Long_animation_frame_timing#例)を参照してください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [長時間アニメーションフレームのタイミング](/ja/docs/Web/API/Performance_API/Long_animation_frame_timing)
- {{domxref("PerformanceLongAnimationFrameTiming")}}

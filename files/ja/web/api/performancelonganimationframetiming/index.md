---
title: PerformanceLongAnimationFrameTiming
slug: Web/API/PerformanceLongAnimationFrameTiming
l10n:
  sourceCommit: 468fcd167cd6f5979b1f6c92583894a281ae886e
---

{{SeeCompatTable}}{{APIRef("Performance API")}}

**`PerformanceLongAnimationFrameTiming`** インターフェイスは長時間アニメーションフレーム API で定義されており、レンダリングを占有し、他のタスクの実行をブロックする長時間アニメーションフレーム (LoAF) のメトリクスを提供します。

`PerformanceLongAnimationFrameTiming` は {{domxref("PerformanceEntry")}} を継承します。

{{InheritanceDiagram}}

## インスタンスプロパティ

このインターフェイスでは、直接次のプロパティを定義しています。

- {{domxref("PerformanceLongAnimationFrameTiming.blockingDuration")}} {{ReadOnlyInline}} {{Experimental_Inline}}
  - : メインスレッドが、ユーザー入力などの優先度の高いタスクに応答できなくなるブロック時間の合計をミリ秒で示す {{domxref("DOMHighResTimeStamp")}} を返します。これは、LoAF 内の `duration` が `50ms` を超える[長いタスク](/ja/docs/Web/API/PerformanceLongTaskTiming#description)をすべて求め、それぞれから `50ms` を引き、レンダリング時間を最長タスクの時間に加えて、結果を合計することで算出します。
- {{domxref("PerformanceLongAnimationFrameTiming.firstUIEventTimestamp")}} {{ReadOnlyInline}} {{Experimental_Inline}}
  - : 現在のアニメーションフレーム中にキューに入れられた最初の UI イベント（マウスイベントやキーボードイベントなど）の時刻を示す {{domxref("DOMHighResTimeStamp")}} を返します。
- {{domxref("PerformanceLongAnimationFrameTiming.paintTime")}} {{ReadOnlyInline}} {{experimental_inline}}
  - : レンダリングフェーズが終了し、アニメーションフレームが開始した時刻を示す {{domxref("DOMHighResTimeStamp","timestamp")}} を返します。
- {{domxref("PerformanceLongAnimationFrameTiming.presentationTime")}} {{ReadOnlyInline}} {{experimental_inline}}
  - : UI の更新が実際に画面に描画された時刻を示す {{domxref("DOMHighResTimeStamp","timestamp")}} を返します。
- {{domxref("PerformanceLongAnimationFrameTiming.renderStart")}} {{ReadOnlyInline}} {{Experimental_Inline}}
  - : {{domxref("Window.requestAnimationFrame()")}} コールバック、スタイルとレイアウトの計算、{{domxref("ResizeObserver")}} コールバック、{{domxref("IntersectionObserver")}} コールバックを含むレンダリングサイクルの開始時刻を示す {{domxref("DOMHighResTimeStamp")}} を返します。
- {{domxref("PerformanceLongAnimationFrameTiming.scripts")}} {{ReadOnlyInline}} {{Experimental_Inline}}
  - : {{domxref("PerformanceScriptTiming")}} インスタンスの配列を返します。
- {{domxref("PerformanceLongAnimationFrameTiming.styleAndLayoutStart")}} {{ReadOnlyInline}} {{Experimental_Inline}}
  - : 現在のアニメーションフレームにおけるスタイルとレイアウトの計算に費やされた期間の開始時刻を示す {{domxref("DOMHighResTimeStamp")}} を返します。

次に示す {{domxref("PerformanceEntry")}} のプロパティも拡張して、説明に従って値を限定または制約します。

- {{domxref("PerformanceEntry.duration")}} {{ReadOnlyInline}} {{Experimental_Inline}}
  - : LoAF 全体を処理するのに要した時間をミリ秒で表す {{domxref("DOMHighResTimeStamp")}} を返します。
- {{domxref("PerformanceEntry.entryType")}} {{ReadOnlyInline}} {{Experimental_Inline}}
  - : 項目型を返します。常に `"long-animation-frame"` です。
- {{domxref("PerformanceEntry.name")}} {{ReadOnlyInline}} {{Experimental_Inline}}
  - : 項目名を返します。常に `"long-animation-frame"` です。
- {{domxref("PerformanceEntry.startTime")}} {{ReadOnlyInline}} {{Experimental_Inline}}
  - : アニメーションフレームが開始した時刻を表す {{domxref("DOMHighResTimeStamp")}} を返します。

## インスタンスメソッド

- {{domxref("PerformanceLongAnimationFrameTiming.toJSON()")}} {{Experimental_Inline}}
  - : `PerformanceLongAnimationFrameTiming` オブジェクトを表す JSON シリアライズ可能なプレーンオブジェクトを返します。{{jsxref("JSON.stringify()")}} によって自動的に呼び出されます。

## 解説

長時間アニメーションフレーム (LoAF) は、50ms を超えて遅延するレンダリング更新です。LoAF によりユーザーインターフェイス (UI) の更新が遅くなると、操作が応答しないように見えたり、アニメーション効果やスクロールが[ジャンク](/ja/docs/Glossary/Jank)（滑らかでない）になったりします。これはしばしばユーザーの不満につながります。

`PerformanceLongAnimationFrameTiming` インターフェイスは、LoAF に関する次の詳細な情報を提供し、開発者が根本的な原因を絞り込むことができるようにします。

- 各 LoAF の詳細なタイムスタンプ。
- {{domxref("PerformanceLongAnimationFrameTiming.scripts")}} プロパティを介した、LoAF の生成に寄与した各スクリプトに関する詳細な情報。スクリプトごとに 1 件ずつ、{{domxref("PerformanceScriptTiming")}} オブジェクトの配列を返します。

## 例

長時間アニメーションフレーム API に関連する例については、[長時間アニメーションフレームのタイミング](/ja/docs/Web/API/Performance_API/Long_animation_frame_timing#例)を参照してください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [長時間アニメーションフレームのタイミング](/ja/docs/Web/API/Performance_API/Long_animation_frame_timing)
- {{domxref("PerformanceScriptTiming")}}

---
title: PerformanceScriptTiming
slug: Web/API/PerformanceScriptTiming
l10n:
  sourceCommit: 468fcd167cd6f5979b1f6c92583894a281ae886e
---

{{SeeCompatTable}}{{APIRef("Performance API")}}

**`PerformanceScriptTiming`** インターフェイスは長時間アニメーションフレーム API で定義されており、長時間アニメーションフレーム (LoAF) の生成に寄与する個々のスクリプトに関するメトリクスを提供します。

`PerformanceScriptTiming` は {{domxref("PerformanceEntry")}} を継承します。

{{InheritanceDiagram}}

## インスタンスプロパティ

このインターフェイスは、長時間アニメーションフレームのパフォーマンス項目に対して、次の {{domxref("PerformanceEntry")}} プロパティを拡張します。

- {{domxref("PerformanceEntry.duration")}} {{ReadOnlyInline}} {{Experimental_Inline}}
  - : スクリプトの実行開始から終了までの経過時間をミリ秒で表す {{domxref("DOMHighResTimeStamp")}} を返します。
- {{domxref("PerformanceEntry.entryType")}} {{ReadOnlyInline}} {{Experimental_Inline}}
  - : 項目型を返します。常に `"script"` です。
- {{domxref("PerformanceEntry.name")}} {{ReadOnlyInline}} {{Experimental_Inline}}
  - : 項目名を返します。常に `"script"` です。
- {{domxref("PerformanceEntry.startTime")}} {{ReadOnlyInline}} {{Experimental_Inline}}
  - : スクリプトの実行開始時刻をミリ秒で表す {{domxref("DOMHighResTimeStamp")}} を返します。

このインターフェイスは、次のプロパティにも対応しています。

- {{domxref("PerformanceScriptTiming.executionStart")}} {{ReadOnlyInline}} {{Experimental_Inline}}
  - : スクリプトのコンパイルが終了し、実行が開始された時刻を示す {{domxref("DOMHighResTimeStamp")}} を返します。
- {{domxref("PerformanceScriptTiming.forcedStyleAndLayoutDuration")}} {{ReadOnlyInline}} {{Experimental_Inline}}
  - : スクリプトが強制レイアウト／スタイルの処理に費やした合計時間をミリ秒で示す {{domxref("DOMHighResTimeStamp")}} を返します。この原因を理解するには、[レイアウトのスラッシングを回避](https://web.dev/articles/avoid-large-complex-layouts-and-layout-thrashing#avoid_layout_thrashing)を参照してください。
- {{domxref("PerformanceScriptTiming.invoker")}} {{ReadOnlyInline}} {{Experimental_Inline}}
  - : 呼び出されたときにスクリプトを実行した機能の識別情報を示す文字列を返します。
- {{domxref("PerformanceScriptTiming.invokerType")}} {{ReadOnlyInline}} {{Experimental_Inline}}
  - : 呼び出されたときにスクリプトを実行した機能の種類を示す文字列を返します。
- {{domxref("PerformanceScriptTiming.pauseDuration")}} {{ReadOnlyInline}} {{Experimental_Inline}}
  - : 同期操作の「一時停止」にスクリプトが費やした合計時間をミリ秒で示す {{domxref("DOMHighResTimeStamp")}} を返します（たとえば、{{domxref("Window.alert()")}} 呼び出しや同期的な {{domxref("XMLHttpRequest")}} など）。
- {{domxref("PerformanceScriptTiming.sourceCharPosition")}} {{ReadOnlyInline}} {{Experimental_Inline}}
  - : LoAF の生成に寄与したスクリプト機能のスクリプト文字位置を表す数値を返します。
- {{domxref("PerformanceScriptTiming.sourceFunctionName")}} {{ReadOnlyInline}} {{Experimental_Inline}}
  - : LoAF の生成に寄与した関数の名前を表す文字列を返します。
- {{domxref("PerformanceScriptTiming.sourceURL")}} {{ReadOnlyInline}} {{Experimental_Inline}}
  - : スクリプトの URL を表す文字列を返します。
- {{domxref("PerformanceScriptTiming.window")}} {{ReadOnlyInline}} {{Experimental_Inline}}
  - : LoAF の原因となるスクリプトが実行されたコンテナー（つまり、最上位の文書または {{htmlelement("iframe")}}）の `window` を表す {{domxref("Window")}} オブジェクトへの参照を返します。
- {{domxref("PerformanceScriptTiming.windowAttribution")}} {{ReadOnlyInline}} {{Experimental_Inline}}
  - : LoAF の原因となるスクリプトが実行されたコンテナー（つまり、最上位の文書または {{htmlelement("iframe")}}）と、現在の文書を実行しているウィンドウとの関係を説明する列挙値を返します。

## インスタンスメソッド

- {{domxref("PerformanceScriptTiming.toJSON()")}} {{Experimental_Inline}}
  - : `PerformanceScriptTiming` オブジェクトを表す JSON シリアライズ可能なプレーンオブジェクトを返します。{{jsxref("JSON.stringify()")}} によって自動的に呼び出されます。

## 解説

長時間アニメーションフレーム (LoAF) は、50ms を超えて遅延するレンダリング更新です。LoAF によりユーザーインターフェイス (UI) の更新が遅くなると、操作が応答しないように見えたり、アニメーション効果やスクロールが[ジャンク](/ja/docs/Glossary/Jank)（滑らかでない）になったりします。これはしばしばユーザーの不満につながります。

`PerformanceScriptTiming` インターフェイス（インスタンスは {{domxref("PerformanceLongAnimationFrameTiming.scripts")}} プロパティを介して取得します）は、LoAF に寄与する個々のスクリプトに関する次の詳細な情報を提供し、開発者が根本的な原因を絞り込むことができるようにします。

- 各スクリプトの詳細なタイムスタンプ。
- 呼び出されたときにスクリプトを実行した機能、つまり呼び出し元の識別情報と型。
- LoAF に寄与したスクリプトのソースファイルに関する詳細情報。URL、関数名、文字位置を含みます。

## 例

長時間アニメーションフレーム API に関連する例については、[長時間アニメーションフレームのタイミング](/ja/docs/Web/API/Performance_API/Long_animation_frame_timing#例)を参照してください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [長時間アニメーションフレームのタイミング](/ja/docs/Web/API/Performance_API/Long_animation_frame_timing)
- {{domxref("PerformanceLongAnimationFrameTiming")}}

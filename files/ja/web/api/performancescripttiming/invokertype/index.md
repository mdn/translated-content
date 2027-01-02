---
title: "PerformanceScriptTiming: invokerType プロパティ"
short-title: invokerType
slug: Web/API/PerformanceScriptTiming/invokerType
l10n:
  sourceCommit: 1b4e6d1156e8471d38deeea1567c35ef412c5f42
---

{{SeeCompatTable}}{{APIRef("Performance API")}}

**`invokerType`** は {{domxref("PerformanceScriptTiming")}} インターフェイスの読み取り専用プロパティで、呼び出されたときにスクリプトを実行した機能の種類を示す文字列を返します。

## 値

スクリプトのエントリーポイントの呼び出し元の種類を示す文字列です。指定可能な値は次のとおりです。

- `"user-callback"`
  - : ウェブプラットフォーム API 内から呼び出される既知のコールバックです。たとえば、{{domxref("Window.setTimeout", "setTimeout()")}} または {{domxref("Window.requestAnimationFrame()")}} です。
- `"event-listener"`
  - : ウェブプラットフォームのイベント用のイベントリスナーです。たとえば [`click`](/ja/docs/Web/API/Element/click_event)、[`load`](/ja/docs/Web/API/Window/load_event)、[`keyup`](/ja/docs/Web/API/Element/keyup_event) です。
- `"resolve-promise"`
  - : ウェブプラットフォームのプロミスが解決された状態のハンドラー関数です。たとえば {{domxref("Window/fetch", "fetch()")}} です。同じプロミスのハンドラーはすべて、プロミスの場合は単一の `"script"` 項目型にまとめられることに注意してください。
- `"reject-promise"`
  - : ウェブプラットフォームのプロミスが拒否された状態のハンドラー関数です。
- `"classic-script"`
  - : 標準スクリプトの評価です（たとえば、{{htmlelement("script")}} 要素や [`import()`](/ja/docs/Web/JavaScript/Reference/Operators/import) 文を介したもの）。
- `"module-script"`
  - : モジュールスクリプトの評価です。

{{domxref("PerformanceScriptTiming.invoker")}} の値の構造は、スクリプトの `invokerType` の値によって異なります。詳しくは `invoker` ページを参照してください。

## 例

長時間アニメーションフレーム API に関連する例については、[長時間アニメーションフレームのタイミング](/ja/docs/Web/API/Performance_API/Long_animation_frame_timing#例)を参照してください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [長時間アニメーションフレームのタイミング](/ja/docs/Web/API/Performance_API/Long_animation_frame_timing)
- {{domxref("PerformanceLongAnimationFrameTiming")}}

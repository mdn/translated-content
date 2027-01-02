---
title: "WorkerGlobalScope: performance プロパティ"
short-title: performance
slug: Web/API/WorkerGlobalScope/performance
l10n:
  sourceCommit: ae380dd2b211ab497e064d4074ff81e71cb91a00
---

{{APIRef("Performance API")}}{{AvailableInWorkers("worker")}}

**`performance`** は {{domxref("WorkerGlobalScope")}} インターフェイスの読み取り専用プロパティで、ワーカーのスコープで実行するコードのパフォーマンス情報を収集するために使用することができる {{domxref("Performance")}} オブジェクトを返します。

パフォーマンス項目はコンテキスト単位です。ワーカースレッドでマークを作成した場合、メインスレッドや他のワーカーには表示されません。

ワーカーコンテキストで利用できるのは以下のパフォーマンスインターフェイスだけであることに注意してください。

- {{domxref("Performance")}}
- {{domxref("PerformanceEntry")}}
- {{domxref("PerformanceMark")}}
- {{domxref("PerformanceMeasure")}}
- {{domxref("PerformanceObserver")}}
- {{domxref("PerformanceObserverEntryList")}}
- {{domxref("PerformanceResourceTiming")}}
- {{domxref("PerformanceServerTiming")}}

## 値

呼び出されるコンテキストのパフォーマンスおよびタイミング関連の情報にアクセスするための {{domxref("Performance")}} オブジェクトです。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("Window.performance")}}

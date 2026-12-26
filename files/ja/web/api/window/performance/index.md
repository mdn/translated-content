---
title: "Window: performance プロパティ"
short-title: performance
slug: Web/API/Window/performance
l10n:
  sourceCommit: ae380dd2b211ab497e064d4074ff81e71cb91a00
---

{{APIRef("Performance API")}}

**`performance`** は {{domxref("Window")}} インターフェイスの読み取り専用プロパティで、{{domxref("Performance")}} オブジェクトを返します。このオブジェクトは、ウィンドウのスコープ内で実行されているコードのパフォーマンス情報を収集するために使用できます。

パフォーマンス項目はコンテキストごとに記録されます。メインスレッド（または他のワーカー）でマークを作成した場合、ワーカースレッドではそのマークを見ることはできません。その逆も同様です。

## 値

ウィンドウのスコープ内で実行されているコードのパフォーマンスおよびタイミング関連情報へのアクセスを提供する {{domxref("Performance")}} オブジェクトです。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("WorkerGlobalScope.performance")}}

---
title: "PerformanceScriptTiming: sourceFunctionName プロパティ"
short-title: sourceFunctionName
slug: Web/API/PerformanceScriptTiming/sourceFunctionName
l10n:
  sourceCommit: 14acf1aa7885157debdf1b6111f4bd10c064ec60
---

{{SeeCompatTable}}{{APIRef("Performance API")}}

**`sourceFunctionName`** は {{domxref("PerformanceScriptTiming")}} インターフェイスの読み取り専用プロパティで、長時間アニメーションフレーム (LoAF) の生成に寄与した関数の名前を表す文字列を返します。

報告される関数名は、遅いサブ関数本体ではなく、スクリプトの「エントリーポイント」、つまりスタックの最上位になることに注意してください。

たとえば、イベントハンドラーが最上位の関数を呼び出し、その関数が遅いサブ関数を呼び出す場合、`source*` フィールドは遅いサブ関数本体ではなく、最上位の関数の名前と位置を報告します。プラットフォーム API に渡された関数が常に報告される関数です。これはパフォーマンス上の理由によるもので、完全なスタックトレースはコストが高いためです。

次のコードスニペットでは、

```js
setTimeout(function libFunc() {
  slowFunction();
});
```

`sourceFunctionName` は `slowFunction`ではなく `libFunc` を報告します。

## 値

文字列です。関数名が見つからない場合は空文字列を返します。

## 例

長時間アニメーションフレーム API に関連する例については、[長時間アニメーションフレームのタイミング](/ja/docs/Web/API/Performance_API/Long_animation_frame_timing#例)を参照してください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [長時間アニメーションフレームのタイミング](/ja/docs/Web/API/Performance_API/Long_animation_frame_timing)
- {{domxref("PerformanceLongAnimationFrameTiming")}}

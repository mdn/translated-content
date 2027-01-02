---
title: "PerformanceScriptTiming: windowAttribution プロパティ"
short-title: windowAttribution
slug: Web/API/PerformanceScriptTiming/windowAttribution
l10n:
  sourceCommit: 1391eec245db45782d4c73572ce7b375cbe43989
---

{{SeeCompatTable}}{{APIRef("Performance API")}}

**`windowAttribution`** は {{domxref("PerformanceScriptTiming")}} インターフェイスの読み取り専用プロパティで、長時間アニメーションフレーム (LoAF) の原因となるスクリプトが実行されたコンテナー（つまり、最上位の文書または {{htmlelement("iframe")}}）と、現在の文書を実行しているウィンドウとの関係を説明する列挙値を返します。

## 値

次のいずれかの列挙値です。

- `"ancestor"`
  - : 現在の文書は、スクリプトが実行された文書の子孫です。スクリプトが実行された文書は `<iframe>` 内に埋め込まれています。
- `"descendant"`
  - : スクリプトは、現在の文書内の `<iframe>` に埋め込まれた子孫文書で実行されました。
- `"other"`
  - : スクリプトが実行された文書の場所を特定できませんでした。
- `"same-page"`
  - : スクリプトは、現在の文書内の `<iframe>` に埋め込まれた現在の文書のバージョンで実行されました。
- `"self"`
  - : スクリプトは現在の文書内で実行されました。

## 例

長時間アニメーションフレーム API に関連する例については、[長時間アニメーションフレームのタイミング](/ja/docs/Web/API/Performance_API/Long_animation_frame_timing#例)を参照してください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [長時間アニメーションフレームのタイミング](/ja/docs/Web/API/Performance_API/Long_animation_frame_timing)
- {{domxref("PerformanceLongAnimationFrameTiming")}}

---
title: Contentful paint （コンテンツフルペイント）
slug: Glossary/Contentful_paint
l10n:
  sourceCommit: 1a2a5b56a689b441ebf3be91b90f15746c5a5a01
---

{{Glossary("First_contentful_paint", "First Contentful Paint (FCP)")}} や {{Glossary("Largest_contentful_paint", "Largest Contentful Paint (LCP)")}} など、いくつかのパフォーマンス指標は「コンテンツフルペイント」という概念を使います。

コンテンツフルペイントは、重要なコンテンツを描画するペイント操作であり、そのためパフォーマンス測定において重要です。背景色の描画のように、ユーザーにとって有用なコンテンツを含まない重要度の低いペイントとは区別されます。たとえば、ページが読み込まれて背景色が設定されても、その後長い間実際のコンテンツが表示されないページは、テキストや画像などのコンテンツを表示するページほど有用ではありません。

何が正確に「コンテンツ」に当たるかは、ある程度ヒューリスティクスに基づいており、ユーザーの知覚や開発者の意図と完全に一致しない場合があります。つまり、画面への描画方法が異なれば、ユーザーには同じに見えても「コンテンツフル」と数えられたり数えられなかったりします。たとえば、背景色を持つ {{htmlelement("div")}} を使うのはコンテンツフルではありませんが、その色に {{htmlelement("img")}} や {{svgelement("svg")}} を使うとコンテンツフルと見なされる場合があります。

コンテンツフルと見なされるペイントの種類は、指標によっても少し異なります。

- FCP はページの読み込み開始を測定することを目的としています。そのため、{{htmlelement("canvas")}} や `<svg>` 要素を含め、[描画するほとんどの要素が含まれます](https://w3c.github.io/paint-timing/#contentful)。`<div>` 要素だけを使うスケルトンスクリーンはコンテンツフルとは数えられません。
- LCP は、ページがほぼ読み込まれてユーザーが使える状態になった時点を測定することを目的としているため、トリガーする前に意味のあるコンテンツがあることを確認しようとします。FCP よりも厳しい基準があり、[タイミング対象](https://w3c.github.io/paint-timing/#timing-eligible)の要素だけをコンテンツフルとして数えます。そのため `<canvas>` や `<svg>` 要素は含まれません。これらは、ページに描画される最大のコンテンツを表すのがいつか（あるいはそもそも表すのか）を測定するのがより難しいためです。さらに、LCP はエントロピーの低い画像も除外します。
- [Interaction Contentful Paint](/en-US/docs/Web/API/InteractionContentfulPaint)、[ソフトナビゲーション](/en-US/docs/Web/API/PerformanceSoftNavigation)、[Element Timing](/ja/docs/Web/API/PerformanceElementTiming)、今後登場する [Container Timing](https://github.com/w3c/container-timing) などの他の指標は、エントロピーの低い画像を除外しないといった小さな違いはあるものの、LCP のモデルに近いものです。

## 関連情報

- 関連する用語集の用語:
  - {{Glossary("First Contentful Paint")}}
  - {{Glossary("Largest Contentful Paint")}}
- パフォーマンス API
  - {{domxref("InteractionContentfulPaint")}}
  - {{domxref("LargestContentfulPaint")}}
  - {{domxref("PerformanceElementTiming")}}
  - {{domxref("PerformancePaintTiming")}}
  - {{domxref("PerformanceSoftNavigation")}}

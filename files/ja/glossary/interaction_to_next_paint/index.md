---
title: Interaction to Next Paint (INP)
slug: Glossary/Interaction_to_next_paint
l10n:
  sourceCommit: 9548e8228e0872c244e3a0622ed0448139995ad6
---

**Interaction to Next Paint** (INP) は、ユーザーの操作（例えば、リンクをクリックする、ボタンをタップする、カスタムの JavaScript で動作するコントロールを使用するなど）に対するウェブサイトの応答性を測定する指標です。

INP は、Google が [Core Web Vitals](https://web.dev/articles/vitals) の指標の 1 つとして設計したもので、2024 年 5 月に {{Glossary("First Input Delay")}} (FID) を置き換えました。INP が FID よりもページの応答性を信頼性高く測定できる理由となる、2 つの重要な違いがあります。

- FID は最初のユーザー操作のみを測定しますが、INP はすべてのユーザー操作を考慮します。
- FID は操作の入力遅延のみを測定しますが、INP はより長い期間を測定します。入力遅延から始まり、イベントハンドラーの処理にかかる時間、そしてブラウザーが次のフレームを描画するまでの表示時間を含みます。

INP は、ウェブページでのユーザー操作から、その操作が処理された後の次のフレーム表示までの最長の時間（ミリ秒単位。ただし一部の外れ値を除く）を測定します。スクロールとズームはこの指標に含まれません。INP は [Event Timing API](/ja/docs/Web/API/PerformanceEventTiming) を使用して計算されます。ネットワークフェッチやファイル読み込みなどの非同期操作は、その処理中にも描画が行われる場合があるため、通常は INP を遅延させません。

ページの存続期間中に対象となるすべての操作が考慮されます。50 回以上の操作がある非常にインタラクティブなページでは、ページ全体の応答性を反映しない極端な外れ値を除外するため、98 パーセンタイル値が使用されます。{{domxref("Performance.interactionCount")}} の値を使用して操作回数を照会することで、ページ上で多数の操作が発生したかどうかを判断できます。

遅延が長いほど、ユーザー体験は悪くなります。[Long Animation Frames API](/ja/docs/Web/API/Performance_API/Long_animation_frame_timing) は、INP が高くなる原因の特定に役立ちます。

## 関連情報

- [Long animation frame timing](/ja/docs/Web/API/Performance_API/Long_animation_frame_timing)
- [PerformanceEventTiming](/ja/docs/Web/API/PerformanceEventTiming)
- {{domxref("Performance.interactionCount")}}
- [INP](https://web.dev/articles/inp) - web.dev (2023)
- [Optimize Interaction to Next Paint](https://web.dev/articles/optimize-inp) - web.dev (2023)
- [Interaction to Next Paint is officially a Core Web Vital](https://web.dev/blog/inp-cwv-launch) - web.dev (2024)

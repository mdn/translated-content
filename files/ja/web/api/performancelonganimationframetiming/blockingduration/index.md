---
title: "PerformanceLongAnimationFrameTiming: blockingDuration プロパティ"
short-title: blockingDuration
slug: Web/API/PerformanceLongAnimationFrameTiming/blockingDuration
l10n:
  sourceCommit: dcef271d72ac6af79454379af98cdb670c417eb5
---

{{SeeCompatTable}}{{APIRef("Performance API")}}

**`blockingDuration`** は {{domxref("PerformanceLongAnimationFrameTiming")}} インターフェイスの読み取り専用プロパティで、メインスレッドが、ユーザー入力などの優先度の高いタスクに応答できなくなるブロック時間の合計をミリ秒で示す {{domxref("DOMHighResTimeStamp")}} を返します。

## 値

{{domxref("DOMHighResTimeStamp")}} です。

## 解説

`blockingDuration` は、LoAF 内の `duration` が `50ms` を超える[長時間タスク](/ja/docs/Web/API/PerformanceLongTaskTiming#解説)をすべて求め、それぞれから `50ms` を引き、レンダリング時間を最長タスクの時間に加えて、結果を合計することで算出します。意味を明確にするため、例を見てみましょう。

処理に合計 145ms かかる JavaScript ファイルを考えます。スクリプトの最初の主要な部分を 65ms で処理した後、残りのスクリプトの実行を第 2 のタスクに分割することを検討できます。この第 2 のタスクの実行には 80ms かかります。このように処理を分割する方法は、タスクとタスクの間にブラウザーがユーザー操作を処理する機会を与えるため、スクリプト全体を 1 つのタスクとして実行する方法よりも好ましいものです。この方法は**イールド** (yielding) と呼ばれています。たとえば、スクリプトの最初の主要な部分を実行した後に {{domxref("Window.setTimeout", "setTimeout()")}} を挿入することでイールドすることができます。

スクリプトの処理方法として、次の 3 つの選択肢があります。

1. 最初の 65ms 後にイールドすると、ブラウザーはスクリプトの残りを実行する前にフレームをレンダリングすることを選択できます。
2. または、ブラウザーはスクリプトの残りを最初に実行し、その後にフレームをレンダリングすることもできます。
3. イールドせず、ブラウザーにスクリプト全体を単一のタスクとして処理させることもできます。

> [!NOTE]
> ブラウザーは一般に、キューに入れた優先度の低いタスクより、ユーザー操作や新しいフレームのレンダリングなどの重要なタスクを優先しようとします。ブラウザーは 16ms ごとに新しいフレームをレンダリングしようとします。

前述のとおり、スクリプトの処理時間は合計 145ms です。UI 更新のレンダリング時間が 10ms だとすると、3 つの選択肢それぞれにおける LoAF のタイミングは次のとおりです。

| オプション | `duration` (LoAF 1) | `blockingDuration` (LoAF1)        | `duration` (LoAF2) | `blockingDuration` (LoAF2) |
| ---------- | ------------------- | --------------------------------- | ------------------ | -------------------------- |
| 1          | 65ms                | 15ms (65 - 50)                    | 80ms               | 40ms (80 + 10 - 50)        |
| 2          | 145ms (65 + 80)     | 55ms ((65 - 50) + (80 + 10 - 50)) | なし\*             | なし\*                     |
| 3          | 145ms (65 + 80)     | 105ms ((65 + 80) + 10 - 50)       | なし\*             | なし\*                     |

`*` オプション 2 と 3 では、LoAF は 1 つだけです。

最初の 2 つのオプションでは、合計の `blockingDuration` が同じ (55ms) になることに注意してください。ブラウザーが作業を分割する方法は異なりますが、合計は同じです。

一方、オプション 3 の `blockingDuration` は、ブラウザーが完全にブロックされ、長時間タスクをまったく中断できないため、はるかに長くなります。これは、イールドすることによって長時間タスクを最適化することの重要性を示しています。ブラウザーがタスクをどのように処理するかにかかわらず、イールドをまったく行わない場合よりブロック時間は短くなります。

LoAF の `duration` と `blockingDuration` の違いは、次のようにまとめることができます。

- `duration` は LoAF の応答時間全体を測定するもので、フレームのレイアウトやペイントなどに時間がかかったかを理解するのに役立ちます。
- `blockingDuration` は、LoAF がメインスレッドをブロックし、ユーザー操作などの優先度の高いタスクに応答できなくなった合計時間を測定するもので、UI が[ジャンク](/ja/docs/Glossary/Jank)になる原因となります。別の言い方をすれば、LoAF が応答性に与える影響を測定するものです。

各タスクの `blockingDuration` が `duration - 50ms` として計算されるのは、50ms を超える応答遅延からユーザーがそれを感じ始めるためです。このしきい値は、ユーザーが動作の遅さを認識し始めるタイミングです。そのため、ジャンクの重大度を判断するには、50ms のしきい値を超える時間を測定することが重要です。詳しくは [Total Blocking Time (TBT)](https://web.dev/articles/tbt) を参照してください。

## 例

長時間アニメーションフレーム API に関連する例については、[長時間アニメーションフレームのタイミング](/ja/docs/Web/API/Performance_API/Long_animation_frame_timing#例)を参照してください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [長時間アニメーションフレームのタイミング](/ja/docs/Web/API/Performance_API/Long_animation_frame_timing)
- {{domxref("PerformanceScriptTiming")}}
- [長時間タスクの最適化](https://web.dev/articles/optimize-long-tasks) - web.dev (2024)

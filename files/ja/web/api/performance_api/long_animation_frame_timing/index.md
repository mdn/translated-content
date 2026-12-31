---
title: 長時間アニメーションフレームタイミング
slug: Web/API/Performance_API/Long_animation_frame_timing
l10n:
  sourceCommit: 2a563c927890794b513523649ccfbbe48d336465
---

{{DefaultAPISidebar("Performance API")}}

**長時間アニメーションフレーム** (LoAF) は、ウェブサイトのユーザー体験に影響を与えることがあります。ユーザーインターフェイス (UI) の更新が遅くなり、操作が反応しないように見えたり、アニメーション効果やスクロールが[ジャンク](/ja/docs/Glossary/Jank)になったりして、ユーザーに不満を与えることがあります。[長時間アニメーションフレーム API](https://w3c.github.io/long-animation-frames/) を使用すると、開発者は長時間アニメーションフレームに関する情報を取得し、その根本的な原因を理解できます。この記事では、長時間アニメーションフレーム API の使用方法を説明します。

## 長時間アニメーションフレームとは

長時間アニメーションフレーム (LoAF) は、レンダリング更新が 50ms を超えて遅延することです。

優れたレスポンシブ性とは、ページが操作に素早く反応することです。これは、ユーザーが必要とする更新を適時に描画し、これらの更新をブロックする要因を避けることを意味します。例えば、Google の [Interaction to Next Paint (INP)](https://web.dev/articles/inp) 指標では、ウェブサイトがページ操作（クリックやキー押下など）に 200ms 以内に反応することを推奨しています。

滑らかなアニメーションでは更新が高速である必要があります。アニメーションを滑らかな 1 秒あたり 60 フレームで動作させるには、各アニメーションフレームを約 16ms (1000/60) 以内にレンダリングする必要があります。

## 長時間アニメーションフレームの監視

LoAF に関する情報を取得して問題の原因を特定するには、標準の {{domxref("PerformanceObserver")}} を使用して、{{domxref("PerformanceEntry.entryType", "entryType")}} が `"long-animation-frame"` のパフォーマンスタイムライン項目を監視します。

```js
const observer = new PerformanceObserver((list) => {
  console.log(list.getEntries());
});

observer.observe({ type: "long-animation-frame", buffered: true });
```

過去の長時間アニメーションフレームは、{{domxref("Performance.getEntriesByType()")}} のようなメソッドを使用して照会することもできます。

```js
const loafs = performance.getEntriesByType("long-animation-frame");
```

ただし、`"long-animation-frame"` 項目のバッファー最大サイズは 200 で、それを超えると新しい項目は破棄されます。このため、`PerformanceObserver` を使用する方法を推奨します。

## `"long-animation-frame"` 項目の調査

型が `"long-animation-frame"` のパフォーマンスタイムライン項目は、{{domxref("PerformanceLongAnimationFrameTiming")}} オブジェクトで表されます。このオブジェクトには、長時間アニメーションフレームの原因となったスクリプトに関する情報を持つ {{domxref("PerformanceScriptTiming")}} オブジェクトの配列を含む {{domxref("PerformanceLongAnimationFrameTiming.scripts", "scripts")}} プロパティがあります。

以下は、単一のスクリプトを含む完全な `"long-animation-frame"` パフォーマンス項目の例です。

```js
({
  blockingDuration: 0,
  duration: 60,
  entryType: "long-animation-frame",
  firstUIEventTimestamp: 11801.099999999627,
  name: "long-animation-frame",
  paintTime: 11862.400000000373,
  presentationTime: 11863.199999999255,
  renderStart: 11858.800000000745,
  scripts: [
    {
      duration: 45,
      entryType: "script",
      executionStart: 11803.199999999255,
      forcedStyleAndLayoutDuration: 0,
      invoker: "DOMWindow.onclick",
      invokerType: "event-listener",
      name: "script",
      pauseDuration: 0,
      sourceURL: "https://web.dev/js/index-ffde4443.js",
      sourceFunctionName: "myClickHandler",
      sourceCharPosition: 17796,
      startTime: 11803.199999999255,
      window: {
        // …Window オブジェクト…
      },
      windowAttribution: "self",
    },
  ],
  startTime: 11802.400000000373,
  styleAndLayoutStart: 11858.800000000745,
});
```

{{domxref("PerformanceEntry")}} 項目が返す標準データに加えて、これは次の注目すべき項目を含みます。

- {{domxref("PerformanceLongAnimationFrameTiming.blockingDuration", "blockingDuration")}}
  - : ユーザー入力など優先度の高いタスクへのメインスレッドの応答がブロックされた時間の合計をミリ秒で示す {{domxref("DOMHighResTimeStamp")}}です。これは、LoAF 内の `duration` が `50ms` を超えるすべての[長時間タスク](/ja/docs/Web/API/PerformanceLongTaskTiming#description)から `50ms` をそれぞれ引き、レンダリング時間を最長タスク時間に加え、その結果を合計して計算します。
- {{domxref("PerformanceLongAnimationFrameTiming.firstUIEventTimestamp", "firstUIEventTimestamp")}}
  - : 現在のアニメーションフレーム中に処理される最初の UI イベント（マウスやキーボードイベントなど）の時刻を示す {{domxref("DOMHighResTimeStamp")}}です。イベント発生から処理までに遅延がある場合、このタイムスタンプはこのアニメーションフレームの開始前になることがあります。
- {{domxref("PerformanceLongAnimationFrameTiming.paintTime", "paintTime")}}
  - : レンダリングフェーズが終了してアニメーションフレームが開始した時刻を示す {{domxref("DOMHighResTimeStamp","タイムスタンプ")}}を返します。
- {{domxref("PerformanceLongAnimationFrameTiming.presentationTime", "presentationTime")}}
  - : UI 更新が実際に画面へ描画された時刻を示す {{domxref("DOMHighResTimeStamp","タイムスタンプ")}}を返します。
- {{domxref("PerformanceLongAnimationFrameTiming.renderStart", "renderStart")}}
  - : レンダリングサイクルの開始時刻を示す {{domxref("DOMHighResTimeStamp")}}です。レンダリングサイクルには、{{domxref("Window.requestAnimationFrame()")}} コールバック、スタイルとレイアウトの計算、{{domxref("ResizeObserver")}} コールバック、{{domxref("IntersectionObserver")}} コールバックが含まれます。
- {{domxref("PerformanceLongAnimationFrameTiming.styleAndLayoutStart", "styleAndLayoutStart")}}
  - : 現在のアニメーションフレームでスタイルとレイアウトの計算に費やされた期間の開始時刻を示す {{domxref("DOMHighResTimeStamp")}}です。
- {{domxref("PerformanceScriptTiming")}} properties:
  - : LoAF の原因となったスクリプトに関する情報を提供するプロパティです。
    - {{domxref("PerformanceScriptTiming.executionStart", "script.executionStart")}}
      - : スクリプトのコンパイルが完了して実行が開始された時刻を示す {{domxref("DOMHighResTimeStamp")}}です。
    - {{domxref("PerformanceScriptTiming.forcedStyleAndLayoutDuration", "script.forcedStyleAndLayoutDuration")}}
      - : スクリプトが強制レイアウトまたはスタイル処理に費やした合計時間をミリ秒で示す {{domxref("DOMHighResTimeStamp")}}です。原因を理解するには[レイアウトスラッシングを避ける](https://web.dev/articles/avoid-large-complex-layouts-and-layout-thrashing#avoid_layout_thrashing)を参照してください。
    - {{domxref("PerformanceScriptTiming.invoker", "script.invoker")}} and {{domxref("PerformanceScriptTiming.invokerType", "script.invokerType")}}
      - : スクリプトの呼び出し方法（例: `"IMG#id.onload"` または `"Window.requestAnimationFrame"`）とスクリプトのエントリーポイントの種類（例: `"event-listener"` または `"resolve-promise"`）を示す文字列値です。
    - {{domxref("PerformanceScriptTiming.pauseDuration", "script.pauseDuration")}}
      - : スクリプトが同期操作を「一時停止」するのに費やした合計時間をミリ秒で示す {{domxref("DOMHighResTimeStamp")}}です（例: {{domxref("Window.alert()")}} 呼び出しや同期 {{domxref("XMLHttpRequest")}}）。
    - {{domxref("PerformanceScriptTiming.sourceCharPosition", "script.sourceCharPosition")}}, {{domxref("PerformanceScriptTiming.sourceFunctionName", "script.sourceFunctionName")}}, and {{domxref("PerformanceScriptTiming.sourceURL", "script.sourceURL")}}
      - : スクリプトの文字位置、関数名、スクリプト URL をそれぞれ表す値です。報告される関数名は、遅いサブ関数本体ではなく、スクリプトの「エントリーポイント」（つまりスタックの最上位）になる点に注意してください。

        たとえば、イベントハンドラーが最上位の関数を呼び出し、その関数が遅いサブ関数を呼び出す場合、`source*` フィールドは遅いサブ関数本体ではなく、最上位の関数の名前と位置を報告します。これは、完全なスタックトレースの取得にコストがかかるためです。

    - {{domxref("PerformanceScriptTiming.windowAttribution", "script.windowAttribution")}} および {{domxref("PerformanceScriptTiming.window", "script.window")}}
      - : スクリプトが実行されたコンテナー（最上位の文書または {{htmlelement("iframe")}}）と最上位の文書との関係を表す列挙値、およびその {{domxref("Window")}} オブジェクトへの参照です。

    > [!NOTE]
    > スクリプト帰属情報は、同一オリジンの `<iframe>` を含め、ページのメインスレッドで実行されるスクリプトに対してのみ提供されます。一方、オリジンをまたぐ `<iframe>`、[ウェブワーカー](/ja/docs/Web/API/Web_Workers_API)、[サービスワーカー](/ja/docs/Web/API/Service_Worker_API)、[拡張機能](/ja/docs/Mozilla/Add-ons/WebExtensions)のコードは、LoAF の長さに影響を与えていても、スクリプト帰属情報を持ちません。

## タイムスタンプの計算

{{domxref("PerformanceLongAnimationFrameTiming")}} クラスが提供するタイムスタンプから、長時間アニメーションフレームについてさらに有用なタイミングを計算できます。

| タイミング                               | 計算式                                                                   |
| ---------------------------------------- | ------------------------------------------------------------------------ |
| 開始時刻                                 | `startTime`                                                              |
| 終了時刻                                 | `startTime + duration`（または `paintTime`/`presentationTime`）          |
| 処理時間                                 | `renderStart ? renderStart - startTime : duration`                       |
| レンダリング時間                         | `renderStart ? (startTime + duration) - renderStart : 0`                 |
| レンダリング: レイアウト前の時間         | `styleAndLayoutStart ? styleAndLayoutStart - renderStart : 0`            |
| レンダリング: スタイルとレイアウトの時間 | `styleAndLayoutStart ? (startTime + duration) - styleAndLayoutStart : 0` |

## 例

### 長時間アニメーションフレーム API の機能検出

{{domxref("PerformanceObserver.supportedEntryTypes_static", "PerformanceObserver.supportedEntryTypes")}} を使用して、長時間アニメーションフレーム API が対応しているかを確認できます。

```js
if (PerformanceObserver.supportedEntryTypes.includes("long-animation-frame")) {
  // LoAF を監視
}
```

### 特定のしきい値を超える LoAF を報告

LoAF のしきい値は 50ms に固定されていますが、パフォーマンスの最適化を始めたばかりのときは報告量が膨大になる可能性があります。最初は LoAF をより高いしきい値で報告し、サイトを改善して最も悪い LoAF を除去していくにつれて、しきい値を徐々に下げることもできます。次のコードは、特定のしきい値を超える LoAF をさらに分析できるように取得します（例えば、分析エンドポイントに送信する場合など）。

```js
const REPORTING_THRESHOLD_MS = 150;

const observer = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    if (entry.duration > REPORTING_THRESHOLD_MS) {
      // この例ではコンソールに出力するが、実際のコードでは分析エンドポイントに送信できる
      console.log(entry.paintTime);
      console.log(entry.presentationTime);
    }
  }
});

observer.observe({ type: "long-animation-frame", buffered: true });
```

長時間アニメーションフレーム項目はかなり大きくなる場合があります。そのため、各項目のどのデータを分析サービスに送信するかを慎重に検討してください。たとえば、項目の概要タイミングとスクリプト URL だけで十分な場合があります。

### 最長のアニメーションフレームの監視

収集するデータ量を減らすため、最長のアニメーションフレーム（上位 5 件または 10 件など）のデータだけを収集したい場合があります。これは次のように処理できます。

```js
MAX_LOAFS_TO_CONSIDER = 10;
let longestBlockingLoAFs = [];

const observer = new PerformanceObserver((list) => {
  longestBlockingLoAFs = longestBlockingLoAFs
    .concat(list.getEntries())
    .sort((a, b) => b.blockingDuration - a.blockingDuration)
    .slice(0, MAX_LOAFS_TO_CONSIDER);
});
observer.observe({ type: "long-animation-frame", buffered: true });

// visibilitychange イベントでデータを報告
document.addEventListener("visibilitychange", () => {
  // この例ではコンソールに出力するが、実際のコードでは分析エンドポイントに送信できる
  console.log(longestBlockingLoAFs);
});
```

### 操作が発生した長時間アニメーションフレームの報告

別の有用な方法として、フレーム中に操作が発生した最も大きな LoAF 項目を送信する方法があります。これは、{{domxref("PerformanceLongAnimationFrameTiming.firstUIEventTimestamp", "firstUIEventTimestamp")}} 値が存在することで検出できます。

次のコードは、フレーム中に操作が発生し、150ms を超えるすべての LoAF 項目をログ出力します。必要に応じて、より高い値または低い値を選択できます。

```js
const REPORTING_THRESHOLD_MS = 150;

const observer = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    if (
      entry.duration > REPORTING_THRESHOLD_MS &&
      entry.firstUIEventTimestamp > 0
    ) {
      // この例ではコンソールに出力するが、実際のコードでは分析エンドポイントに送信できる
      console.log(entry);
    }
  }
});

observer.observe({ type: "long-animation-frame", buffered: true });
```

### 長時間アニメーションフレームにおける共通スクリプトパターンの特定

別の方法として、LoAF 項目に最も頻繁に現れるスクリプトを調べる方法があります。最も問題のあるスクリプトを特定するために、スクリプトまたは文字位置のレベルでデータを報告できます。これは、パフォーマンス上の問題を引き起こすテーマやプラグインが複数のサイトで使用されている場合に有用です。

LoAF 内の共通スクリプト（またはサードパーティーオリジン）の実行時間を合計して報告することで、単一のサイトまたはサイト群における LoAF の共通原因を特定できます。

たとえば、スクリプトを URL ごとにグループ化して合計時間を表示するには次のようにします。

```js
const observer = new PerformanceObserver((list) => {
  const allScripts = list.getEntries().flatMap((entry) => entry.scripts);
  const scriptSource = [
    ...new Set(allScripts.map((script) => script.sourceURL)),
  ];
  const scriptsBySource = scriptSource.map((sourceURL) => [
    sourceURL,
    allScripts.filter((script) => script.sourceURL === sourceURL),
  ]);
  const processedScripts = scriptsBySource.map(([sourceURL, scripts]) => ({
    sourceURL,
    count: scripts.length,
    totalDuration: scripts.reduce(
      (subtotal, script) => subtotal + script.duration,
      0,
    ),
  }));
  processedScripts.sort((a, b) => b.totalDuration - a.totalDuration);
  // この例ではコンソールに出力するが、実際のコードでは分析エンドポイントに送信できる
  console.table(processedScripts);
});

observer.observe({ type: "long-animation-frame", buffered: true });
```

## 長時間タスク API との比較

長時間アニメーションフレーム API の前身は[長時間タスク API](https://wicg.github.io/longtasks/)（{{domxref("PerformanceLongTaskTiming")}} を参照）です。どちらの API も目的と使用方法が似ており、メインスレッドを 50ms 以上ブロックする[長時間タスク](/ja/docs/Glossary/Long_task)に関する情報を公開します。

ウェブサイトで発生する長時間タスクの数を減らすことは有用です。長時間タスクはレスポンシブ性の問題を引き起こすためです。たとえば、メインスレッドが長時間タスクを処理している間にユーザーがボタンをクリックすると、長時間タスクが完了するまでクリックへの UI 応答が遅延します。一般的には、重要な操作をその間に処理できるよう、長時間タスクを複数の小さなタスクに分割します。

ただし、長時間タスク APIには次の制限があります。

- 1 つのアニメーションフレームは、それぞれが 50ms 未満の複数のタスクで構成されていても、合計ではメインスレッドをブロックすることがあります。長時間アニメーションフレーム API はアニメーションフレーム全体を単位として扱うことでこの問題を解決します。
- {{domxref("PerformanceLongTaskTiming")}} 項目型が公開する情報は、{{domxref("PerformanceLongAnimationFrameTiming")}} 型よりも限定的です。たとえば、長時間タスクが発生したコンテナーはわかりますが、それを発生させたスクリプトや関数はわかりません。
- 長時間タスク API が提供するビューは不完全で、一部の重要なタスクを除外する場合があります。一部の更新（たとえばレンダリング）は別のタスクで発生しますが、その操作の「総処理量」を正確に測定するには、その更新を引き起こした直前の実行と一緒に扱うのが理想です。

## 関連情報

- [長時間タスクの最適化](https://web.dev/articles/optimize-long-tasks) - web.dev (2024)
- [長時間タスク API の限界](https://github.com/w3c/long-animation-frames#where-long-tasks-fall-short) - 長時間アニメーションフレーム API explainer (2024)<sup>(英語)</sup>

---
title: IIR フィルターの使用
slug: Web/API/Web_Audio_API/Using_IIR_filters
l10n:
  sourceCommit: 87adaa5384b1015690f3435ce0ba64ac097764eb
---

{{DefaultAPISidebar("Web Audio API")}}

[ウェブオーディオ API](/ja/docs/Web/API/Web_Audio_API) の **`IIRFilterNode`** インターフェイスは、一般的な[無限インパルス応答](https://ja.wikipedia.org/wiki/無限インパルス応答) (IIR) フィルターを実装する {{domxref("AudioNode")}} プロセッサーです。この種のフィルターは、トーン制御機器やグラフィックイコライザーの実装に使用できます。また、フィルター応答の引数を指定して必要に応じて調整できます。この記事では、IIR フィルターを実装して簡単な例で使用する方法を説明します。

## デモ

このガイドの簡単な例では、再生と一時停止を切り替える再生/一時停止ボタン、IIR フィルターのオン/オフを切り替えて音色を変えるトグルボタンを提供しています。また、音声の周波数応答を描画するキャンバスを提供しているので、IIR フィルターがどのような効果を持つか確認できます。

![再生ボタンとフィルターのオン/オフを切り替えるトグルボタン、およびフィルターを適用した後に得られるフィルター周波数を示す折れ線グラフを備えたデモです。](iir-filter-demo.png)

[完全なデモ](https://mdn.github.io/webaudio-examples/iirfilter-node/)も確認できます。[GitHub のソースコード](https://github.com/mdn/webaudio-examples/tree/main/iirfilter-node)も参照してください。ソースコードには、低域通過周波数ごとに異なる係数値がいくつか含まれています。`filterNumber` 定数を 0 ～ 3 の値に変更すると、利用可能なさまざまな効果を確認できます。

## ブラウザーの対応

[IIR フィルター](/ja/docs/Web/API/IIRFilterNode)は最近のブラウザーで十分に対応されています。ただし、[バイクワッドフィルター](/ja/docs/Web/API/BiquadFilterNode)のようなウェブオーディオ API の古い機能よりも、最近実装されたものです。

## IIRFilterNode

ウェブオーディオ API には、{{domxref("IIRFilterNode")}} インターフェイスがあります。これは何で、すでに紹介した {{domxref("BiquadFilterNode")}} とどのように異なるのでしょうか。

IIR フィルターは**無限インパルス応答フィルター**です。これは、音声とデジタル信号処理で使用されるフィルターの主な 2 種類のうちの 1 つです。もう 1 つは FIR（**有限インパルス応答フィルター**）です。[IIR フィルターと FIR フィルターの概要](https://dspguru.com/dsp/faqs/iir/basics/)<sup>(英語)</sup>も参照できます。

[バイクワッドフィルター](https://www.mathworks.com/help/dsphdl/ref/biquadfilter.html)<sup>(英語)</sup>は、実際には無限インパルス応答フィルターの特定の型です。よく使用される型で、ウェブオーディオ API にはすでにノードとして存在します。このノードを選ぶと、複雑な処理が代わりに行われます。例えば、音声から低周波数を除去するには、[type](/ja/docs/Web/API/BiquadFilterNode/type) を `highpass` に設定し、除去（カットオフ）する周波数を指定します。

{{domxref("IIRFilterNode")}} を {{domxref("BiquadFilterNode")}} の代わりに使用する場合は、あらかじめ設定された型を選ぶだけでなく、自分でフィルターを作成します。そのため、ハイパスフィルター、ローパスフィルター、またはより特殊なフィルターを作成できます。IIR フィルターノードが有用なのは、利用可能な設定の中に目的に合うものがない場合でも独自のフィルターを作成できるからです。また、オーディオグラフでハイパスフィルターとバンドパスフィルターが必要な場合、通常必要となる 2 つのバイクワッドフィルターノードの代わりに、1 つの IIR フィルターノードを使用できます。

IIR フィルターノードでは、フィルターに必要な `feedforward` 値と `feedback` 値を自分で設定します。これらの値がフィルターの特性を決定します。一方、この処理には複雑な計算が伴います。

詳しく学ぶには、[IIR フィルターの背後にある数学に関する情報](https://www.staff.ncl.ac.uk/oliver.hinton/eee305/Chapter5.pdf)<sup>(英語)</sup>があります。これは信号処理理論の領域に入ります。難しいと感じても心配する必要はありません。

IIR フィルターノードを試す際に役立つ値が必要な場合は、[計算済みの値の表](https://www.dspguide.com/CH20.PDF)<sup>(英語)</sup>があります。リンク先 PDF の 4 ページと 5 ページでは、`an` の値が `feedForward` の値を、`bn` の値が `feedback` を表しています。[musicdsp.org](https://www.musicdsp.org/en/latest/)<sup>(英語)</sup> も、さまざまなフィルターとそのデジタル実装について詳しく知るための優れた情報源です。

これらを踏まえて、ウェブオーディオ API を使用して IIR フィルターを作成するコードを見てみましょう。

## IIRFilter の係数の設定

IIR フィルターを作成するときは、オプションとして `feedforward` と `feedback` の係数を渡します（係数は値を表現する方法です）。この 2 つの引数は配列で、それぞれ 20 項目を超えることはできません。

係数を設定するとき、`feedforward` の値をすべてゼロにすることはできません。そうするとフィルターに何も送られないためです。例えば、次のような値は使用できます。

```js
const feedForward = [0.00020298, 0.0004059599, 0.00020298];
```

`feedback` の値をゼロで始めることはできません。そうすると最初の処理でフィードバックされるものがなくなるためです。

```js
const feedBack = [1.0126964558, -1.9991880801, 0.9873035442];
```

> [!NOTE]
> これらの値は、[ウェブオーディオ API 仕様のフィルター特性](https://webaudio.github.io/web-audio-api/#filters-characteristics)で指定されているローパスフィルターに基づいて計算されています。このフィルターノードの普及に伴い、さらなる係数値を収集できるようになるはずです。

## オーディオグラフで IIRFilter を使用する

コンテキストとフィルターノードを作成しましょう。

```js
const audioCtx = new AudioContext();

const iirFilter = audioCtx.createIIRFilter(feedForward, feedBack);
```

再生する音源が必要です。独自の関数 `playSoundNode()` を使用して設定します。この関数は、既存の {{domxref("AudioBuffer")}} から[バッファーソースを作成](/ja/docs/Web/API/BaseAudioContext/createBufferSource)し、デフォルトの出力先に接続し、再生を開始して返します。

```js
function playSourceNode(audioContext, audioBuffer) {
  const soundSource = audioContext.createBufferSource();
  soundSource.buffer = audioBuffer;
  soundSource.connect(audioContext.destination);
  soundSource.start();
  return soundSource;
}
```

再生ボタンを押すと、この関数が呼び出されます。再生ボタンの HTML は次のようになります。

```html
<button
  class="button-play"
  role="switch"
  data-playing="false"
  aria-pressed="false">
  再生
</button>
```

`click` イベントリスナーは次のように開始します。

```js
playButton.addEventListener("click", () => {
  if (playButton.dataset.playing === "false") {
    srcNode = playSourceNode(audioCtx, sample);
    // …
  }
});
```

IIR フィルターのオン/オフを切り替えるトグルも同様の方法で設定します。まず HTML は次のとおりです。

```html
<button
  class="button-filter"
  role="switch"
  data-filteron="false"
  aria-pressed="false"
  aria-labelledby="label"
  disabled></button>
```

フィルターボタンの `click` ハンドラーは、ソースと出力先の間にあるグラフへ `IIRFilter` を接続します。

```js
filterButton.addEventListener("click", () => {
  if (filterButton.dataset.filteron === "false") {
    srcNode.disconnect(audioCtx.destination);
    srcNode.connect(iirFilter).connect(audioCtx.destination);
    // …
  }
});
```

### 周波数応答

{{domxref("IIRFilterNode")}} インスタンスで使用できるメソッドは `getFrequencyResponse()` 1 つです。このメソッドを使用すると、フィルターに渡される音声の周波数に対して何が起きているかを確認できます。

このメソッドで得られるデータを使用して、作成したフィルターの周波数プロットを描画しましょう。

配列を 3 つ作成する必要があります。1 つは振幅応答と位相応答を取得する周波数の値、残りの 2 つはデータを受け取るための空の配列です。これらの配列はすべて [`Float32Array`](/ja/docs/Web/JavaScript/Reference/Global_Objects/Float32Array) 型で、同じサイズでなければなりません。

```js
// 周波数応答の配列
const totalArrayItems = 30;
let myFrequencyArray = new Float32Array(totalArrayItems);
const magResponseOutput = new Float32Array(totalArrayItems);
const phaseResponseOutput = new Float32Array(totalArrayItems);
```

データを取得する周波数の値を、最初の配列に設定しましょう。

```js
myFrequencyArray = myFrequencyArray.map((item, index) => 1.4 ** index);
```

線形アプローチを使用することもできますが、周波数を扱う場合は対数アプローチの方が適しています。配列の項目が進むにつれて大きくなる周波数の値で配列を埋めましょう。

それでは、応答データを取得しましょう。

```js
iirFilter.getFrequencyResponse(
  myFrequencyArray,
  magResponseOutput,
  phaseResponseOutput,
);
```

このデータを使用して、フィルターの周波数プロットを描画できます。二次元キャンバスコンテキストで描画します。

```js
// canvas 要素を作成して DOM に追加
const canvasContainer = document.querySelector(".filter-graph");
const canvasEl = document.createElement("canvas");
canvasContainer.appendChild(canvasEl);

// 二次元コンテキストを設定し、寸法を設定
const canvasCtx = canvasEl.getContext("2d");
const width = canvasContainer.offsetWidth;
const height = canvasContainer.offsetHeight;
canvasEl.width = width;
canvasEl.height = height;

// 背景を塗りつぶし
canvasCtx.fillStyle = "white";
canvasCtx.fillRect(0, 0, width, height);

// サイズに基づいて余白を設定
const spacing = width / 16;
const fontSize = Math.floor(spacing / 1.5);

// 軸を描画
canvasCtx.lineWidth = 2;
canvasCtx.strokeStyle = "grey";

canvasCtx.beginPath();
canvasCtx.moveTo(spacing, spacing);
canvasCtx.lineTo(spacing, height - spacing);
canvasCtx.lineTo(width - spacing, height - spacing);
canvasCtx.stroke();

// 軸は周波数ごとのゲイン。ラベルを作成
canvasCtx.font = `${fontSize}px sans-serif`;
canvasCtx.fillStyle = "grey";
canvasCtx.fillText("1", spacing - fontSize, spacing + fontSize);
canvasCtx.fillText("g", spacing - fontSize, (height - spacing + fontSize) / 2);
canvasCtx.fillText("0", spacing - fontSize, height - spacing + fontSize);
canvasCtx.fillText("Hz", width / 2, height - spacing + fontSize);
canvasCtx.fillText("20k", width - spacing, height - spacing + fontSize);

// 振幅応答データを反復処理し、フィルターをプロット
canvasCtx.beginPath();

magResponseOutput.forEach((magResponseData, i) => {
  if (i === 0) {
    canvasCtx.moveTo(spacing, height - magResponseData * 100 - spacing);
  } else {
    canvasCtx.lineTo(
      (width / totalArrayItems) * i,
      height - magResponseData * 100 - spacing,
    );
  }
});

canvasCtx.stroke();
```

## まとめ

これが IIRFilter のデモです。基本的な使い方を示し、有用性と仕組みを理解する助けになったはずです。

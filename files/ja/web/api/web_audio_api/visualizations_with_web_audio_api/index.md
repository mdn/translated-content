---
title: ウェブオーディオ API によるビジュアル化
slug: Web/API/Web_Audio_API/Visualizations_with_Web_Audio_API
l10n:
  sourceCommit: 32635edcbc8635a6ad1f7b771454e69316f2bd60
---

{{DefaultAPISidebar("Web Audio API")}}

ウェブオーディオ API の最も興味深い機能の一つが、音源から周波数、波形、その他のデータを抽出し、それを使用して視覚化を作成できることです。この記事では、その方法と基本的な使用例をいくつか説明します。

> [!NOTE]
> すべてのコードスニペットの実際の例は、[Voice-change-O-matic](https://mdn.github.io/webaudio-examples/voice-change-o-matic/)<sup>(英語)</sup> のデモで確認できます。

## 基本概念

音源からデータを抽出するには、{{ domxref("AnalyserNode") }} が必要です。これは、{{ domxref("BaseAudioContext.createAnalyser") }} メソッドを使用して作成できます。

```js
const audioCtx = new AudioContext();
const analyser = audioCtx.createAnalyser();
```

例えば、次のように、このノードをソースと出力先の間のある地点で音源に接続します。

```js
const source = audioCtx.createMediaStreamSource(stream);
source.connect(analyser);
analyser.connect(distortion);
distortion.connect(audioCtx.destination);
```

> [!NOTE]
> 入力がソースに直接、または別のノードを介して接続されている限り、アナライザーの出力を別のノードに接続する必要はありません。

アナライザーノードは、{{ domxref("AnalyserNode.fftSize") }} プロパティ値として指定した内容に応じて、特定の周波数領域で高速フーリエ変換 (FFT) を使用してオーディオデータをキャプチャします。値を指定しない場合のデフォルトは 2048 です。

> [!NOTE]
> また、{{ domxref("AnalyserNode.minDecibels") }} および {{ domxref("AnalyserNode.maxDecibels") }} を使用して FFT データのスケーリング範囲の最小値と最大値を指定したり、{{ domxref("AnalyserNode.smoothingTimeConstant") }} を使用してさまざまなデータ平滑化定数を指定したりすることもできます。使い方の詳細は、それぞれのページを参照してください。

データをキャプチャするには、周波数データを取得する {{ domxref("AnalyserNode.getFloatFrequencyData()") }} および {{ domxref("AnalyserNode.getByteFrequencyData()") }} メソッドと、波形データを取得する {{ domxref("AnalyserNode.getByteTimeDomainData()") }} および {{ domxref("AnalyserNode.getFloatTimeDomainData()") }} メソッドを使用します。

これらのメソッドはデータを指定された配列にコピーするため、メソッドを呼び出す前に、データを受け取る新しい配列を作成する必要があります。一つ目のメソッドは 32 ビットの浮動小数点数を生成し、二つ目と三つ目のメソッドは 8 ビットの符号なし整数を生成するため、標準の JavaScript 配列ではなく、扱うデータに応じて {{jsxref("Float32Array")}} または {{jsxref("Uint8Array")}} 配列を使用する必要があります。

例えば、FFT サイズを 2048 で扱っているとします。{{ domxref("AnalyserNode.frequencyBinCount") }} は FFT サイズの半分の値で、この値を Uint8Array() の長さ引数として渡します。これは、その FFT サイズで収集するデータポイントの数です。

```js
analyser.fftSize = 2048;
const bufferLength = analyser.frequencyBinCount;
const dataArray = new Uint8Array(bufferLength);
```

実際にデータを取得して配列にコピーするには、配列を引数として渡して、必要なデータ収集メソッドを呼び出します。

```js
analyser.getByteTimeDomainData(dataArray);
```

オーディオデータを配列に取り込んだ時点で、HTML の {{ htmlelement("canvas") }} にプロットするなど、好きな方法で可視化できます。

いくつかの具体例を見てみましょう。

## 波形/オシロスコープの作成

オシロスコープの視覚化を作成するには（[Voice-change-O-matic](https://github.com/mdn/webaudio-examples/blob/main/voice-change-o-matic/scripts/app.js#L142)<sup>(英語)</sup> の元のコードを作成した [Soledad Penadés](https://soledadpenades.com/)<sup>(英語)</sup> に感謝します）、前の節で説明した標準的なパターンに従ってバッファーを設定します。

```js
analyser.fftSize = 2048;
const bufferLength = analyser.frequencyBinCount;
const dataArray = new Uint8Array(bufferLength);
```

次に、新しい視覚化表示の準備をするために、キャンバスに描画済みの内容をクリアします。

```js
canvasCtx.clearRect(0, 0, WIDTH, HEIGHT);
```

ここで `draw()` 関数を定義します。この関数では、次の処理を行います。

1. `requestAnimationFrame()` を使用して、描画関数の開始後も繰り返し実行します。
2. 時間領域のデータを取得し、配列にコピーします。
3. 最初にキャンバスを単色で塗りつぶします。
4. 描画する波形の線幅とストローク色を設定し、パスの描画を開始します。
5. 描画する線の各区間の幅を、キャンバスの幅を配列の長さ（前述のとおり `frequencyBinCount` と等しい）で割って決定し、各線の区間を描画する位置を示す `x` 変数を定義します。
6. 配列内の各データポイントの値に基づいてバッファー内の各点に対応する小さな波形の区間の位置を決定し、その位置まで線を引くループを実行します。
7. 最後にキャンバスの右端中央で線を終え、定義したストロークを描画します。

```js
function draw() {
  const drawVisual = requestAnimationFrame(draw);
  analyser.getByteTimeDomainData(dataArray);
  // 単色で塗りつぶし
  canvasCtx.fillStyle = "rgb(200 200 200)";
  canvasCtx.fillRect(0, 0, WIDTH, HEIGHT);
  // パスを開始
  canvasCtx.lineWidth = 2;
  canvasCtx.strokeStyle = "rgb(0 0 0)";
  canvasCtx.beginPath();
  // 波形の各点を描画
  const sliceWidth = WIDTH / bufferLength;
  let x = 0;
  for (let i = 0; i < bufferLength; i++) {
    const v = dataArray[i] / 128.0;
    const y = v * (HEIGHT / 2);

    if (i === 0) {
      canvasCtx.moveTo(x, y);
    } else {
      canvasCtx.lineTo(x, y);
    }

    x += sliceWidth;
  }

  // 線を描画
  canvasCtx.lineTo(WIDTH, HEIGHT / 2);
  canvasCtx.stroke();
}
```

このコードの最後では、`draw()` 関数を呼び出してプロセス全体を開始します。

```js
draw();
```

これにより、1 秒間に数回更新される、見やすい波形表示が得られます。

![音声信号の波形を示す、オシロスコープの黒い波形の線](wave.png)

## 周波数棒グラフの作成

次に作成するサウンド視覚化は、Winamp のような周波数棒グラフです。Voice-change-O-matic にあるものを見て、どのように実装されているか確認しましょう。

まず、アナライザーとデータ配列を設定し、`clearRect()` で現在のキャンバス表示を消去します。これまでとの唯一の違いは、FFT サイズを大幅に小さくすることです。これにより、グラフの各バーを細い線ではなくバーとして十分に表示できます。

```js
analyser.fftSize = 256;
const bufferLength = analyser.frequencyBinCount;
const dataArray = new Uint8Array(bufferLength);

canvasCtx.clearRect(0, 0, WIDTH, HEIGHT);
```

次に、`draw()` 関数を開始し、`requestAnimationFrame()` を使用してループを設定し、表示データが更新され続けるようにします。また、アニメーションフレームごとに表示をクリアします。

```js
function draw() {
  drawVisual = requestAnimationFrame(draw);

  analyser.getByteFrequencyData(dataArray);

  canvasCtx.fillStyle = "rgb(0 0 0)";
  canvasCtx.fillRect(0, 0, WIDTH, HEIGHT);

  // ...
}
```

ここでは、キャンバスの幅をバーの数（バッファーの長さ）で割った値を `barWidth` に設定します。ただし、幅に 2.5 を乗じます。日常的に聞く音の多くは特定の低周波数帯域にあるため、ほとんどの周波数には音声データがないと判断されるからです。空のバーを大量に表示したくないため、目立つ高さで表示されるバーを横にずらし、キャンバス全体を埋めます。

また、`barHeight` 変数と、現在のバーをキャンバス上のどの位置に描画するかを記録する `x` 変数を設定します。

```js
function draw() {
  // ...
  const barWidth = (WIDTH / bufferLength) * 2.5;
  let barHeight;
  let x = 0;
  // ...
}
```

前と同様に、for ループを開始し、`dataArray` の各値を処理します。それぞれについて、配列の値を `barHeight` に設定し、`barHeight` に基づいて塗りつぶし色を設定します（バーが高いほど明るく表示されます）。また、キャンバス上で `x` ピクセルの位置に、幅 `barWidth`、高さ `barHeight / 2` のバーを描画します（すべてのバーをキャンバスに収めるため、最終的に各バーの高さを半分にしました）。

各バーの垂直方向のオフセット位置は、`HEIGHT - barHeight / 2` です。これは、垂直位置を 0 に設定した場合のようにバーをキャンバスの上端から下方向に伸ばすのではなく、キャンバスの下端から上方向に伸ばしたいためです。そのため、垂直位置にキャンバスの高さから `barHeight / 2` を引いた値を設定します。これにより、各バーはキャンバスの途中から下端まで描画されます。

```js
function draw() {
  // ...
  for (let i = 0; i < bufferLength; i++) {
    barHeight = dataArray[i] / 2;

    canvasCtx.fillStyle = `rgb(${barHeight + 100} 50 50)`;
    canvasCtx.fillRect(x, HEIGHT - barHeight / 2, barWidth, barHeight);

    x += barWidth + 1;
  }
  // ...
}
```

ここでも、コードの最後に `draw()` 関数を呼び出して、プロセス全体を開始します。

```js
draw();
```

このコードでは、次のような結果が得られます。

![棒グラフ上の赤い棒の列で、音声信号における各周波数の強度を示す](bar-graph.png)

> [!NOTE]
> この記事に記載されている例では、{{ domxref("AnalyserNode.getByteFrequencyData()") }} と {{ domxref("AnalyserNode.getByteTimeDomainData()") }} の使い方を示しています。{{ domxref("AnalyserNode.getFloatFrequencyData()") }} と {{ domxref("AnalyserNode.getFloatTimeDomainData()") }} を示す動作例については、[Voice-change-O-matic-float-data](https://mdn.github.io/voice-change-o-matic-float-data/)<sup>(英語)</sup> のデモを参照してください。これは元の [Voice-change-O-matic](https://mdn.github.io/webaudio-examples/voice-change-o-matic/)<sup>(英語)</sup> とまったく同じですが、符号なしバイトデータではなく Float データを使用しています。詳細はソースコードの[この節](https://github.com/mdn/webaudio-examples/blob/main/voice-change-o-matic/scripts/app.js#L155)<sup>(英語)</sup>を参照してください。

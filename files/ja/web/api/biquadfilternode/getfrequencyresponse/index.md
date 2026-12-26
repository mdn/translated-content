---
title: "BiquadFilterNode: getFrequencyResponse() メソッド"
short-title: getFrequencyResponse()
slug: Web/API/BiquadFilterNode/getFrequencyResponse
l10n:
  sourceCommit: 5b85e27155260155bd829fc6d4b98ca2c476b2d1
---

{{ APIRef("Web Audio API") }}

`getFrequencyResponse()` は {{domxref("BiquadFilterNode")}} インターフェイスのメソッドで、現在のフィルタリングアルゴリズムの設定を使用し、指定された周波数の配列に含まれる周波数に対する周波数応答を計算します。

出力配列の `magResponseOutput` と `phaseResponseOutput` は、このメソッドを呼び出す前に作成する必要があります。それぞれ、入力周波数値の配列 (`frequencyArray`) と同じサイズでなければなりません。

## 構文

```js-nolint
getFrequencyResponse(frequencyArray, magResponseOutput, phaseResponseOutput)
```

### 引数

- `frequencyArray`
  - : フィルター処理する周波数の配列をヘルツ単位で格納した {{jsxref("Float32Array")}}。
- `magResponseOutput`
  - : `frequencyArray` 内の各周波数値について、計算された周波数応答の振幅を受け取る {{jsxref("Float32Array")}}。
    `frequencyArray` 内の周波数が 0.0 から `sampleRate`/2 の範囲外の場合（{{domxref("BaseAudioContext/sampleRate", "sampleRate")}} は {{domxref("AudioContext")}} のサンプリングレート）、この配列内の対応する値は {{jsxref("NaN")}} になります。これらは単位のない値です。
- `phaseResponseOutput`
  - : 入力 `frequencyArray` 内の各周波数値について、計算された位相応答の値をラジアン単位で受け取る {{jsxref("Float32Array")}}。
    `frequencyArray` 内の周波数が 0.0 から `sampleRate`/2 の範囲外の場合（{{domxref("BaseAudioContext/sampleRate", "sampleRate")}} は {{domxref("AudioContext")}} のサンプリングレート）、この配列内の対応する値は {{jsxref("NaN")}} になります。

### 返値

なし ({{jsxref("undefined")}})。

### 例外

- `InvalidAccessError` {{domxref("DOMException")}}
  - : 指定された 3 つの配列の長さがすべて同じではありません。

## 例

以下の例では、メディアストリームにバイクワッドフィルターを使用しています（完全なデモは [stream-source-buffer デモ](https://mdn.github.io/webaudio-examples/stream-source-buffer/) または[ソースコード](https://github.com/mdn/webaudio-examples/blob/main/stream-source-buffer/index.html)<sup>(英語)</sup>を参照してください）。
このデモでは、5 つのサンプル周波数に対するバイクワッドフィルターの周波数応答を取得します。
まず、入力周波数を格納する配列と、出力の振幅および位相の値を受け取る配列として、必要な 3 つの {{jsxref("Float32Array")}} を作成します。

```js
const myFrequencyArray = new Float32Array(5);
myFrequencyArray[0] = 1000;
myFrequencyArray[1] = 2000;
myFrequencyArray[2] = 3000;
myFrequencyArray[3] = 4000;
myFrequencyArray[4] = 5000;

const magResponseOutput = new Float32Array(5);
const phaseResponseOutput = new Float32Array(5);
```

次に、結果を格納するための {{htmlelement("ul")}} 要素を HTML で作成し、JavaScript でその参照を取得します。

```html
<p>バイクワッドフィルターの周波数応答:</p>
<ul class="freq-response-output"></ul>
```

```js
const freqResponseOutput = document.querySelector(".freq-response-output");
```

最後に、バイクワッドフィルターを作成した後、`getFrequencyResponse()` を使用して応答データを生成し配列に格納してから、各データセットを反復処理し、ページ下部の読みやすいリストとして出力します。

```js
const biquadFilter = audioCtx.createBiquadFilter();
biquadFilter.type = "lowshelf";
biquadFilter.frequency.value = 1000;
biquadFilter.gain.value = range.value;

// …

function calcFrequencyResponse() {
  biquadFilter.getFrequencyResponse(
    myFrequencyArray,
    magResponseOutput,
    phaseResponseOutput,
  );

  for (let i = 0; i <= myFrequencyArray.length - 1; i++) {
    const listItem = document.createElement("li");
    listItem.textContent = `: 振幅 ${magResponseOutput[i]}、位相 ${phaseResponseOutput[i]} ラジアン`;
    listItem.insertBefore(
      document.createElement("strong"),
      listItem.firstChild,
    ).textContent = `${myFrequencyArray[i]}Hz`;
    freqResponseOutput.appendChild(listItem);
  }
}

calcFrequencyResponse();
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [ウェブオーディオ API の使用](/ja/docs/Web/API/Web_Audio_API/Using_Web_Audio_API)

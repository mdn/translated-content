---
title: "BiquadFilterNode: Q プロパティ"
short-title: Q
slug: Web/API/BiquadFilterNode/Q
l10n:
  sourceCommit: 77d90a23ee0a3b5486a7963f68ad4e56efb06a7b
---

{{APIRef("Web Audio API")}}

**`Q`** は {{domxref("BiquadFilterNode")}} インターフェイスのプロパティで、[Q 値](https://ja.wikipedia.org/wiki/Q値)（または「品質係数」）を表す倍精度浮動小数点数の [a レート](/ja/docs/Web/API/AudioParam#a-rate)の {{domxref("AudioParam")}} です。

## 値

{{domxref("AudioParam")}} です。{{domxref("AudioParam/defaultValue", "defaultValue")}} は `1`、{{domxref("AudioParam/minValue", "minValue")}} と {{domxref("AudioParam/maxValue", "maxValue")}} は ±(2<sup>128</sup> - 2<sup>104</sup>)、つまりおよそ ±3.403e38 です。これは単精度浮動小数点数の範囲です。

実際の値の範囲は、フィルターの {{domxref("BiquadFilterNode/type", "type")}} に依存します。

- `lowpass` と `highpass` では、`Q` の値は dB 単位として解釈されます。これらのフィルターの値の範囲は [-Q, Q] です。
  ここで Q は、10<sup>Q/20</sup> が上記の限界をオーバーフローしない最大の値です。およそ 770.63678 です。
- `bandpass`、`notch`、`allpass`、`peaking` では、`Q` の値はフィルターの帯域幅に関連し、正である必要がありますが、上記より厳密な上限はありません。
- `lowshelf` と `highshelf` フィルターでは使用しません。

> [!NOTE]
> 返される `AudioParam` は読み取り専用ですが、それが表す値は読み取り専用ではありません。

## 例

次の例は、AudioContext を使用してバイクワッドフィルターノードを作成する基本的な使い方を示しています。
より完全な適用例や詳細については、[Voice-change-O-matic](https://github.com/mdn/webaudio-examples/tree/main/voice-change-o-matic)<sup>(英語)</sup> デモを参照してください（関連コードについては [app.js の 108–193 行目](https://github.com/mdn/webaudio-examples/blob/main/voice-change-o-matic/scripts/app.js#L108-L193)<sup>(英語)</sup>を参照）。

```js
const audioCtx = new AudioContext();

// アプリで使用するさまざまなオーディオノードを設定
const analyser = audioCtx.createAnalyser();
const distortion = audioCtx.createWaveShaper();
const gainNode = audioCtx.createGain();
const biquadFilter = audioCtx.createBiquadFilter();
const convolver = audioCtx.createConvolver();

// ノードを接続

source = audioCtx.createMediaStreamSource(stream);
source.connect(analyser);
analyser.connect(distortion);
distortion.connect(biquadFilter);
biquadFilter.connect(convolver);
convolver.connect(gainNode);
gainNode.connect(audioCtx.destination);

// バイクワッドフィルターを操作

biquadFilter.type = "lowshelf";
biquadFilter.frequency.value = 1000;
biquadFilter.gain.value = 25;

biquadFilter.type = "peaking";
biquadFilter.frequency.value = 1000;
biquadFilter.Q.value = 100;
biquadFilter.gain.value = 25;
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [ウェブオーディオ API の使用](/ja/docs/Web/API/Web_Audio_API/Using_Web_Audio_API)

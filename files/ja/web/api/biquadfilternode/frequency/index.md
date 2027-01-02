---
title: "BiquadFilterNode: frequency プロパティ"
short-title: frequency
slug: Web/API/BiquadFilterNode/frequency
l10n:
  sourceCommit: 77d90a23ee0a3b5486a7963f68ad4e56efb06a7b
---

{{ APIRef("Web Audio API") }}

`frequency` は {{domxref("BiquadFilterNode")}} インターフェイスのプロパティで、現在のフィルタリングアルゴリズムにおける周波数をヘルツ (Hz) 単位で表す倍精度浮動小数点数の [a レート](/ja/docs/Web/API/AudioParam#a-rate)の {{domxref("AudioParam")}} です。

デフォルト値は `350` で、公称範囲は `10` から[ナイキスト周波数](https://en.wikipedia.org/wiki/Nyquist_frequency)<sup>(英語)</sup>（サンプリングレートの半分）までです。

## 値

{{domxref("AudioParam")}}。

> [!NOTE]
> 返される `AudioParam` は読み取り専用ですが、それが表す値は読み取り専用ではありません。

## 例

次の例は、AudioContext を使用してバイクワッドフィルターノードを作成する基本的な使い方を示しています。
動作する完全な例については、[voice-change-o-matic](https://mdn.github.io/webaudio-examples/voice-change-o-matic/) デモ（[ソースコード](https://github.com/mdn/webaudio-examples/tree/main/voice-change-o-matic)<sup>(英語)</sup>も参照）を確認してください。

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
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [ウェブオーディオ API の使用](/ja/docs/Web/API/Web_Audio_API/Using_Web_Audio_API)

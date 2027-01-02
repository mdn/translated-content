---
title: "BiquadFilterNode: detune プロパティ"
short-title: detune
slug: Web/API/BiquadFilterNode/detune
l10n:
  sourceCommit: 77d90a23ee0a3b5486a7963f68ad4e56efb06a7b
---

{{ APIRef("Web Audio API") }}

**`detune`** は {{domxref("BiquadFilterNode")}} インターフェイスのプロパティで、周波数のずれを[セント](https://en.wikipedia.org/wiki/Cent_%28music%29)<sup>(英語)</sup>単位で表す [a レート](/ja/docs/Web/API/AudioParam#a-rate)の {{domxref("AudioParam")}} です。

## 値

[a レート](/ja/docs/Web/API/AudioParam#a-rate)の {{domxref("AudioParam")}}。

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
biquadFilter.detune.value = 100;
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [ウェブオーディオ API の使用](/ja/docs/Web/API/Web_Audio_API/Using_Web_Audio_API)

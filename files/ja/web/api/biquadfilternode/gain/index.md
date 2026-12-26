---
title: "BiquadFilterNode: gain プロパティ"
short-title: gain
slug: Web/API/BiquadFilterNode/gain
l10n:
  sourceCommit: 77d90a23ee0a3b5486a7963f68ad4e56efb06a7b
---

{{ APIRef("Web Audio API") }}

**`gain`** は {{domxref("BiquadFilterNode")}} インターフェイスのプロパティで、現在のフィルタリングアルゴリズムで使用される[ゲイン](<https://ja.wikipedia.org/wiki/利得_(電気工学)>)を表す倍精度浮動小数点数の [a レート](/ja/docs/Web/API/AudioParam#a-rate)の {{domxref("AudioParam")}} です。

値が正の場合は実際のゲインを表し、負の場合は減衰を表します。

dB 単位で表され、デフォルト値は `0` で、公称範囲は `-40` から `40` までです。

## 値

{{domxref("AudioParam")}}。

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
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [ウェブオーディオ API の使用](/ja/docs/Web/API/Web_Audio_API/Using_Web_Audio_API)

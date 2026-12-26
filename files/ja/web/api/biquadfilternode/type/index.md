---
title: "BiquadFilterNode: type プロパティ"
short-title: type
slug: Web/API/BiquadFilterNode/type
l10n:
  sourceCommit: 77d90a23ee0a3b5486a7963f68ad4e56efb06a7b
---

{{APIRef("Web Audio API")}}

`type` は {{domxref("BiquadFilterNode")}} インターフェイスのプロパティで、ノードが実装しているフィルタリングアルゴリズムの種類を定義する文字列 (列挙) 値です。

## 値

[BiquadFilterType](https://webaudio.github.io/web-audio-api/#idl-def-BiquadFilterType)<sup>(英語)</sup>を表す文字列（列挙子）です。

## `type` の値とその意味

<table class="standard-table">
  <tbody>
    <tr>
      <th scope="row"><code>type</code></th>
      <th scope="col">説明</th>
      <th scope="col"><code>frequency</code></th>
      <th scope="col"><code>Q</code></th>
      <th scope="col"><code>gain</code></th>
    </tr>
    <tr>
      <th scope="row"><code>lowpass</code></th>
      <td>
        12 dB/オクターブのロールオフを持つ標準的な二次共振ローパスフィルターです。
        カットオフ周波数より低い周波数は通過し、カットオフ周波数より高い
        周波数は減衰します。
      </td>
      <td>カットオフ周波数です。</td>
      <td>
        カットオフ周波数付近で周波数がどれだけピークになるかを示します。
        値が大きいほどピークも大きくなります。
      </td>
      <td><em>使用しません</em></td>
    </tr>
    <tr>
      <th scope="row"><code>highpass</code></th>
      <td>
        12 dB/オクターブのロールオフを持つ標準的な二次共振ハイパスフィルターです。
        カットオフ周波数より低い周波数は減衰し、カットオフ周波数より高い周波数は
        通過します。
      </td>
      <td>カットオフ周波数です。</td>
      <td>
        カットオフ周波数付近で周波数がどれだけピークになるかを示します。
        値が大きいほどピークも大きくなります。
      </td>
      <td><em>使用しません</em></td>
    </tr>
    <tr>
      <th scope="row"><code>bandpass</code></th>
      <td>
        標準的な二次バンドパスフィルターです。指定された周波数範囲外の
        周波数は減衰し、範囲内の周波数は通過します。
      </td>
      <td>周波数範囲の中心です。</td>
      <td>
        周波数帯域の幅を制御します。<code>Q</code> の値が
        大きいほど周波数帯域は広くなります。
      </td>
      <td><em>使用しません</em></td>
    </tr>
    <tr>
      <th scope="row"><code>lowshelf</code></th>
      <td>
        標準的な二次ローシェルフフィルターです。指定周波数より低い
        周波数はブーストまたは減衰し、指定周波数より高い周波数は
        変化しません。
      </td>
      <td>
        ブーストまたは減衰を受ける周波数の上限です。
      </td>
      <td><em>使用しません</em></td>
      <td>
        適用するブースト量を dB 単位で示します。負の場合は減衰になります。
      </td>
    </tr>
    <tr>
      <th scope="row"><code>highshelf</code></th>
      <td>
        標準的な二次ハイシェルフフィルターです。指定周波数より高い
        周波数はブーストまたは減衰し、指定周波数より低い周波数は
        変化しません。
      </td>
      <td>
        ブーストまたは減衰を受ける周波数の下限です。
      </td>
      <td><em>使用しません</em></td>
      <td>
        適用するブースト量を dB 単位で示します。負の場合は減衰になります。
      </td>
    </tr>
    <tr>
      <th scope="row"><code>peaking</code></th>
      <td>
        範囲内の周波数はブーストまたは減衰し、範囲外の周波数は
        変化しません。
      </td>
      <td>
        ブーストまたは減衰を受ける周波数範囲の中央です。
      </td>
      <td>
        周波数帯域の幅を制御します。<code>Q</code> の値が
        大きいほど周波数帯域は広くなります。
      </td>
      <td>
        適用するブースト量を dB 単位で示します。負の場合は減衰になります。
      </td>
    </tr>
    <tr>
      <th scope="row"><code>notch</code></th>
      <td>
        標準的な
        <a href="https://en.wikipedia.org/wiki/Band-stop_filter">ノッチ</a
        ><sup>(英語)</sup>
        フィルターで、「バンドストップ」または
        「バンドリジェクション」フィルターとも呼ばれます。バンドパスフィルターとは逆で、
        指定された周波数範囲外の周波数は通過し、
        範囲内の周波数は減衰します。
      </td>
      <td>周波数範囲の中心です。</td>
      <td>
        周波数帯域の幅を制御します。<code>Q</code> の値が
        大きいほど周波数帯域は広くなります。
      </td>
      <td><em>使用しません</em></td>
    </tr>
    <tr>
      <th scope="row"><code>allpass</code></th>
      <td>
        標準的な二次
        <a
          href="https://en.wikipedia.org/wiki/All-pass_filter#Digital_Implementation"
          >オールパス</a
        ><sup>(英語)</sup>
        フィルターです。すべての周波数を通過させますが、
        各周波数間の位相関係を変更します。
      </td>
      <td>
        <a href="https://en.wikipedia.org/wiki/Group_delay_and_phase_delay"
          >群遅延</a
        ><sup>(英語)</sup>が最大となる周波数、つまり位相遷移の
        中心が発生する周波数です。
      </td>
      <td>
        中間周波数での遷移の急峻さを制御します。この引数が
        大きいほど、遷移はより急峻で大きくなります。
      </td>
      <td><em>使用しません</em></td>
    </tr>
  </tbody>
</table>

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

---
title: BiquadFilterNode
slug: Web/API/BiquadFilterNode
l10n:
  sourceCommit: 3e543cdfe8dddfb4774a64bf3decdcbab42a4111
---

{{APIRef("Web Audio API")}}

`BiquadFilterNode` インターフェイスは単純な低次フィルターを表し、{{domxref("BaseAudioContext/createBiquadFilter", "createBiquadFilter()")}} メソッドを使用して作成します。さまざまな種類のフィルター、トーンコントロール機器、グラフィックイコライザーを表すことができる {{domxref("AudioNode")}} です。`BiquadFilterNode` は常に、入力と出力をそれぞれ 1 つだけ持ちます。

{{InheritanceDiagram}}

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">入力数</th>
      <td><code>1</code></td>
    </tr>
    <tr>
      <th scope="row">出力数</th>
      <td><code>1</code></td>
    </tr>
    <tr>
      <th scope="row">チャンネルカウントモード</th>
      <td><code>"max"</code></td>
    </tr>
    <tr>
      <th scope="row">チャンネル数</th>
      <td><code>2</code> (デフォルトのカウントモードでは使用されません)</td>
    </tr>
    <tr>
      <th scope="row">チャンネルの解釈</th>
      <td><code>"speakers"</code></td>
    </tr>
  </tbody>
</table>

## コンストラクター

- {{domxref("BiquadFilterNode.BiquadFilterNode", "BiquadFilterNode()")}}
  - : 新しい `BiquadFilterNode` オブジェクトのインスタンスを作成します。

## インスタンスプロパティ

親である {{domxref("AudioNode")}} からプロパティを継承します。

> [!NOTE]
> 返される `AudioParam` オブジェクトは読み取り専用ですが、それらが表す値は読み取り専用ではありません。

- {{domxref("BiquadFilterNode.frequency")}} {{ReadOnlyInline}}
  - : [a レート](/ja/docs/Web/API/AudioParam#a-rate)の {{domxref("AudioParam")}} で、現在のフィルタリングアルゴリズムにおいてヘルツ (Hz) 単位で測定される周波数を表す倍精度浮動小数点数です。
- {{domxref("BiquadFilterNode.detune")}} {{ReadOnlyInline}}
  - : [a レート](/ja/docs/Web/API/AudioParam#a-rate)の {{domxref("AudioParam")}} で、[セント](<https://ja.wikipedia.org/wiki/セント_(音楽)>)単位で周波数のずれを表します。
- {{domxref("BiquadFilterNode.Q")}} {{ReadOnlyInline}}
  - : [a レート](/ja/docs/Web/API/AudioParam#a-rate)の {{domxref("AudioParam")}} で、[Q 値](https://ja.wikipedia.org/wiki/Q値)（または「品質係数」）を表す倍精度浮動小数点数です。
- {{domxref("BiquadFilterNode.gain")}} {{ReadOnlyInline}}
  - : [a レート](/ja/docs/Web/API/AudioParam#a-rate)の {{domxref("AudioParam")}} で、現在のフィルタリングアルゴリズムで使用される[ゲイン](https://en.wikipedia.org/wiki/Gain)<sup>(英語)</sup>を表す倍精度浮動小数点数です。
- {{domxref("BiquadFilterNode.type")}}
  - : ノードが実装しているフィルタリングアルゴリズムの種類を定義する文字列値です。

    <table class="standard-table">
      <caption>
        フィルターの型に応じた各引数の意味
        （detune は型に関係なく意味が同じなので、以下には記載しません）
      </caption>
      <thead>
        <tr>
          <th scope="row"><code>type</code></th>
          <th scope="col">説明</th>
          <th scope="col"><code>frequency</code></th>
          <th scope="col"><code>Q</code></th>
          <th scope="col"><code>gain</code></th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <th scope="row"><code>lowpass</code></th>
          <td>
            12 dB/オクターブのロールオフを持つ標準的な二次共振ローパスフィルターです。
            カットオフ周波数より低い周波数は通過し、より高い周波数は
            減衰します。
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
            カットオフ周波数より低い周波数は減衰し、より高い周波数は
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
            大きいほど周波数帯域は狭くなります。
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
            大きいほど周波数帯域は狭くなります。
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
            大きいほど周波数帯域は狭くなります。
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

## インスタンスメソッド

親である {{domxref("AudioNode")}} からメソッドを継承します。

- {{domxref("BiquadFilterNode.getFrequencyResponse()")}}
  - : 現在のフィルター引数の設定から、指定された周波数配列の周波数応答を計算します。

## 例

`AudioContext` を使用してバイクワッドフィルターノードを作成する方法を示すコード例については、[`AudioContext.createBiquadFilter`](/ja/docs/Web/API/BaseAudioContext/createBiquadFilter#例)を参照してください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [ウェブオーディオ API の使用](/ja/docs/Web/API/Web_Audio_API/Using_Web_Audio_API)

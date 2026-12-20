---
title: "MediaStreamTrack: getCapabilities() メソッド"
short-title: getCapabilities()
slug: Web/API/MediaStreamTrack/getCapabilities
l10n:
  sourceCommit: c26d4cc8e9b10c504587531c49fa82b7b646be18
---

{{APIRef("Media Capture and Streams")}}

**`getCapabilities()`** は {{domxref("MediaStreamTrack")}} インターフェイスのメソッドで、プラットフォームと{{Glossary("user agent", "ユーザーエージェント")}}に基づいて、関連付けられた `MediaStreamTrack` の制約可能プロパティごとに、受け入れ可能な値または値の範囲を詳述したオブジェクトを返します。

ブラウザーの能力がわかったら、スクリプトは {{domxref("MediaStreamTrack.applyConstraints", "applyConstraints()")}} を使用して、理想的な設定または許容可能な設定に一致するようトラックを構成するよう要求できます。
制約可能プロパティの操作方法の詳細については、[能力、制約、設定](/ja/docs/Web/API/Media_Capture_and_Streams_API/Constraints)を参照してください。

## 構文

```js-nolint
getCapabilities()
```

### 引数

なし。

### 返値

`MediaTrackCapabilities` オブジェクトは、ユーザーエージェントが対応する制約可能プロパティごとに、対応している値または値の範囲を指定します。すべてのトラックですべてのプロパティが利用できるわけではなく、利用できるメンバーはトラックが音声か映像かによって異なります。以下のメンバーを含むことがあります。

音声トラックと映像トラックの両方で利用可能:

- `deviceId`
  - : キャプチャー機器を識別する文字列です。
- `groupId`
  - : 関連する機器をグループ化する文字列です。

> [!NOTE]
> 歴史的な理由により、これらの 2 つのプロパティは、ほかのすべての能力と同様の文字列配列ではなく、文字列です。

音声トラックのみで利用可能:

- `autoGainControl`
  - : 論理値の配列です。ソースが自動ゲイン制御に対応していない場合は、単一の `false` が報告されます。自動ゲイン制御をオフにできない場合は、単一の `true` が報告されます。スクリプトが機能を制御できる場合は、ソースが `true` と `false` の両方を報告します。
- `channelCount`
  - : 対応するチャンネル数の範囲を示す、`min` と `max` プロパティ（いずれも負でない整数）を持つ範囲オブジェクトです。
- `echoCancellation`
  - : エコーキャンセルに対応しているかを示す論理値または文字列の配列です。ソースがエコーキャンセルに対応していない場合は、単一の `false` が報告されます。ソースがエコーキャンセルに対応している場合は、配列は `true` で始まります。スクリプトが機能を制御できる場合は、配列は `true, false` で始まります。さらに、ソースがキャンセル対象の音声ソースの制御に対応している場合、配列には `"all"` および/または `"remote-only"` が含まれます。
- `latency`
  - : 音声が開始してからデータが利用可能になるまでの予想待ち時間（秒）を示す、`min` と `max` プロパティ（いずれも数値）を持つ範囲オブジェクトです。
- `noiseSuppression`
  - : ノイズ抑制が利用可能かを示す論理値の配列です。ソースがノイズ抑制に対応していない場合は、単一の `false` が報告されます。ノイズ抑制をオフにできない場合は、単一の `true` が報告されます。スクリプトが機能を制御できる場合は、ソースが `true` と `false` の両方を報告します。
- `sampleRate`
  - : 対応する音声サンプルレートの範囲を示す、`min` と `max` プロパティ（いずれも負でない整数）を持つ範囲オブジェクトです。
- `sampleSize`
  - : 対応する線形サンプルサイズの範囲（ビット単位）を示す、`min` と `max` プロパティ（いずれも負でない整数）を持つ範囲オブジェクトです。

映像トラックのみで利用可能:

- `aspectRatio`
  - : 対応する映像のアスペクト比（幅を高さで割った値）の範囲を示す、`min` と `max` プロパティ（いずれも数値）を持つ範囲オブジェクトです。
- `facingMode`
  - : カメラの向きを示す文字列の配列です。対応する値については {{domxref("MediaTrackConstraints.facingMode")}} を参照してください。一部の端末では複数の facing mode が報告されることがあります。例えば、ユーザーに向けた複数のカメラを持つハイエンドなテレプレゼンスソリューションでは、ユーザーの左側にあるカメラが `"left"` と `"user"` の両方を報告することがあります。
- `frameRate`
  - : 対応するフレームレートの範囲（1 秒あたりのフレーム数）を示す、`min` と `max` プロパティ（いずれも数値）を持つ範囲オブジェクトです。
- `height`
  - : 対応する高さの範囲（ピクセル単位）を示す、`min` と `max` プロパティ（いずれも負でない整数）を持つ範囲オブジェクトです。
- `width`
  - : 対応する幅の範囲（ピクセル単位）を示す、`min` と `max` プロパティ（いずれも負でない整数）を持つ範囲オブジェクトです。
- `resizeMode`
  - : ユーザーエージェントがカメラの解像度から必要な解像度を導き出す方法を示す文字列の配列です。対応する値については {{domxref("MediaTrackConstraints.resizeMode")}} を参照してください。`"none"` は常に含まれます。

各プロパティの意味の詳細については、{{domxref("MediaTrackConstraints")}} を参照してください。

## 例

次のスニペットを実行すると、ローカルのカメラとマイクへのアクセス許可を求められます。許可が与えられると、それぞれの {{domxref("MediaStreamTrack")}} の能力を詳述する `MediaTrackCapabilities` オブジェクトがコンソールに記録されます。

```js
navigator.mediaDevices
  .getUserMedia({ video: true, audio: true })
  .then((stream) => {
    const tracks = stream.getTracks();
    tracks.map((t) => console.log(t.getCapabilities()));
  });
```

能力オブジェクトの例は次のようになります。

```json
{
  "autoGainControl": [true, false],
  "channelCount": {
    "max": 1,
    "min": 1
  },
  "deviceId": "jjxEMqxIhGdryqbTjDrXPWrkjy55Vte70kWpMe3Lge8=",
  "echoCancellation": [true, false],
  "groupId": "o2tZiEj4MwOdG/LW3HwkjpLm1D8URat4C5kt742xrVQ=",
  "noiseSuppression": [true, false]
}
```

オブジェクトの正確な内容は、ブラウザーとメディアハードウェアによって異なります。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("InputDeviceInfo.getCapabilities()")}}: `MediaTrackCapabilities` オブジェクトを返す

---
title: "HTMLMediaElement: currentTime プロパティ"
short-title: currentTime
slug: Web/API/HTMLMediaElement/currentTime
l10n:
  sourceCommit: b9569fcd65bb09ea7e032ef0938185eccdc2d9c4
---

{{APIRef("HTML DOM")}}

{{domxref("HTMLMediaElement")}} インターフェイスの **`currentTime`** プロパティは、現在の再生時間を秒単位で示します。

`currentTime` の値を変更すると、メディアは新しい時刻にシークされます。

## 値

現在の再生時刻を秒単位で示す倍精度浮動小数点値です。

メディアがまだ再生されていない場合、 `currentTime` の値は {{domxref("HTMLMediaElement.play", "play()")}} メソッドが呼ばれたときに再生が開始されるメディア内の時刻位置を示しています。

`currentTime`に新しい値を設定すると、メディアが利用可能であれば、指定された時刻にシークします。

ライブストリーミングされたメディアなど、再生時間が不明なメディアでは、ブラウザーがメディアバッファーから時間切れのメディア部分を取得できない可能性があります。
また、タイムラインが 0 秒で始まらないメディアは、そのタイムラインの最も早い時刻より前にシークすることはできません。

秒単位のメディアの長さは、 {{domxref("HTMLMediaElement.duration", "duration")}}プロパティを用いて決定することができます。

## 使用上の注意

### 時間精度

ブラウザーは、スクリプトで指定された値を含め、`currentTime` にタイマーの丸めを適用しません。シークによって、実際の再生位置はメディアが対応する位置に調整される場合があります。

`currentTime` の値は、現在の再生位置のおおよその値です。ブラウザーは再生が進むにつれてこの値を更新します。[HTML 仕様](https://html.spec.whatwg.org/multipage/media.html#official-playback-position)では、スクリプトの実行中は報告される再生位置を安定させる必要があります。

更新頻度はブラウザーとメディア再生パイプラインによって異なります。そのため、連続して読み取っても、{{jsxref("Date.now()")}} が進んでいる場合でも同じ `currentTime` が返されることがあります。値の小数点以下の桁数は、更新頻度や、表示される音声や動画との一致精度を示すものではありません。

例えば、再生中に連続して読み取ると、次のような値になる場合があります。

```js
video.currentTime;
// 値の例:
// 23.404
// 23.404
// 23.452
// …
```

## 例

```js
const video = document.createElement("video");
console.log(video.currentTime);
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("HTMLMediaElement")}}: `HTMLMediaElement.currentTime` プロパティを定義しているインターフェイス
- {{domxref("HTMLMediaElement.fastSeek()")}}: 時刻をセットする他の方法
- {{domxref("HTMLMediaElement.duration")}}: 秒単位のメディアの再生時間

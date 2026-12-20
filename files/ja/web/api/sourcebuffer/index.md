---
title: SourceBuffer
slug: Web/API/SourceBuffer
l10n:
  sourceCommit: a4fcf79b60471db6f148fa4ba36f2cdeafbbeb70
---

{{APIRef("Media Source Extensions")}}{{AvailableInWorkers("window_and_dedicated")}}

**`SourceBuffer`** インターフェイスは、{{domxref("MediaSource")}} オブジェクトを介して {{domxref("HTMLMediaElement")}} に渡されて再生されるメディアのチャンク（大きな塊）を表します。 これは、1 つまたは複数のメディアセグメントで構成できます。

{{InheritanceDiagram}}

## インスタンスプロパティ

- {{domxref("SourceBuffer.appendWindowEnd")}}
  - : 追加ウィンドウの終わりのタイムスタンプを制御します。
- {{domxref("SourceBuffer.appendWindowStart")}}
  - : 追加ウィンドウ（[append window](https://w3c.github.io/media-source/#append-window)）の始まりのタイムスタンプを制御します。 これは、`SourceBuffer` に追加されるメディアデータをフィルタリングするために使用できるタイムスタンプの範囲です。 この範囲内のタイムスタンプを持つコード化されたメディアフレームは追加されますが、範囲外のものは除外されます。
- {{domxref("SourceBuffer.audioTracks")}} {{ReadOnlyInline}}
  - : `SourceBuffer` 内に現在含まれている音声トラックのリスト。
- {{domxref("SourceBuffer.buffered")}} {{ReadOnlyInline}}
  - : `SourceBuffer` に現在バッファーされている時間範囲を返します。
- {{domxref("SourceBuffer.mode")}}
  - : `SourceBuffer` 内のメディアセグメントの順序を、任意の順序で追加できるか、または厳密な順序で保持する必要があるかを制御します。
- {{domxref("SourceBuffer.textTracks")}} {{ReadOnlyInline}} {{Experimental_Inline}}
  - : `SourceBuffer` 内に現在含まれているテキストトラックのリストです。
- {{domxref("SourceBuffer.timestampOffset")}}
  - : その後 `SourceBuffer` に追加されるメディアセグメント内のタイムスタンプに適用されるオフセットを制御します。
- {{domxref("SourceBuffer.updating")}} {{ReadOnlyInline}}
  - : 論理値で、`SourceBuffer` が現在更新されているか、つまり {{domxref("SourceBuffer.appendBuffer", "appendBuffer()")}} または {{domxref("SourceBuffer.remove", "remove()")}} の操作が現在進行中かを示します。
- {{domxref("SourceBuffer.videoTracks")}} {{ReadOnlyInline}}
  - : `SourceBuffer` 内に現在含まれている動画トラックのリストです。

## インスタンスメソッド

_親インターフェイスである {{domxref("EventTarget")}} からメソッドを継承しています。_

- {{domxref("SourceBuffer.abort()")}}
  - : 現在のセグメントを中止し、セグメントパーサーをリセットします。
- {{domxref("SourceBuffer.appendBuffer()")}}
  - : {{jsxref("ArrayBuffer")}}、{{jsxref("TypedArray")}}、{{jsxref("DataView")}} のいずれかのオブジェクトからのメディアセグメントデータを `SourceBuffer` に追加します。
- {{domxref("SourceBuffer.appendBufferAsync()")}} {{Non-standard_Inline}} {{Experimental_Inline}}
  - : 指定されたバッファーを `SourceBuffer` に非同期的に追加するプロセスを開始します。 バッファが追加されると満たされる {{jsxref("Promise")}} を返します。
- {{domxref("SourceBuffer.changeType()")}}
  - : 今後の {{domxref("SourceBuffer.appendBuffer", "appendBuffer()")}} の呼び出しで、新しいデータが準拠することを期待する {{Glossary("MIME type","MIME タイプ")}}を変更します。
- {{domxref("SourceBuffer.remove()")}}
  - : `SourceBuffer` から特定の時間範囲内のメディアセグメントを削除します。
- {{domxref("SourceBuffer.removeAsync()")}} {{Non-standard_Inline}} {{Experimental_Inline}}
  - : 指定された範囲のメディアセグメントを `SourceBuffer` から非同期的に削除するプロセスを開始します。 一致するすべてのセグメントが削除されると満たされる {{jsxref("Promise")}} を返します。

## イベント

- {{domxref("SourceBuffer.abort_event", "abort")}}
  - : {{domxref("SourceBuffer.appendBuffer()")}} アルゴリズムの実行中に {{domxref("SourceBuffer.abort()")}} または {{domxref("MediaSource.removeSourceBuffer()")}} メソッドが呼び出されたため、バッファーの追加が中止されたときに発生します。 {{domxref("SourceBuffer.updating")}} は `true` から `false` に変更されます。
- {{domxref("SourceBuffer.error_event", "error")}}
  - : {{domxref("SourceBuffer.appendBuffer", "appendBuffer()")}} 操作の処理中にエラーが発生したときに発生します。 {{domxref("SourceBuffer.updating")}} は `true` から `false` に変更されます。
- {{domxref("SourceBuffer.update_event", "update")}}
  - : {{domxref("SourceBuffer.appendBuffer()")}} または {{domxref("SourceBuffer.remove()")}} が完了するたびに発生します。 {{domxref("SourceBuffer.updating")}} は `true` から `false` に変更されます。
- {{domxref("SourceBuffer.updateend_event", "updateend")}}
  - : {{domxref("SourceBuffer.appendBuffer", "appendBuffer()")}} または {{domxref("SourceBuffer.remove", "remove()")}} 操作が（必ずしも成功とは限らない形で）完了した後に発生します。 このイベントは、`update`、`error`、`abort` イベントの後に発生します。
- {{domxref("SourceBuffer.updatestart_event", "updatestart")}}
  - : {{domxref("SourceBuffer.appendBuffer", "appendBuffer()")}} または {{domxref("SourceBuffer.remove", "remove()")}} 操作が開始されたときに発生します。 {{domxref("SourceBuffer.updating", "updating")}} は `false` から `true` に変更されます。

## 例

### 動画をチャンクごとに読み込む

次の例では、動画をチャンクごとに可能な限り高速で読み込み、できるだけ早く再生します。

完全なコードは <https://github.com/mdn/dom-examples/tree/main/sourcebuffer> で確認でき、デモは <https://mdn.github.io/dom-examples/sourcebuffer/> でライブで試せます。

```js
const video = document.querySelector("video");

const assetURL = "frag_bunny.mp4";
// Blink はコーデックに関して詳細な指定が必要
const mimeCodec = 'video/mp4; codecs="avc1.42E01E, mp4a.40.2"';

function loadVideo() {
  if (MediaSource.isTypeSupported(mimeCodec)) {
    const mediaSource = new MediaSource();
    console.log(mediaSource.readyState); // closed
    video.src = URL.createObjectURL(mediaSource);
    mediaSource.addEventListener("sourceopen", sourceOpen);
  } else {
    console.error("Unsupported MIME type or codec: ", mimeCodec);
  }
}

async function sourceOpen() {
  console.log(this.readyState); // open
  const sourceBuffer = this.addSourceBuffer(mimeCodec);
  const response = await fetch(assetURL);
  const buffer = await response.arrayBuffer();
  sourceBuffer.addEventListener("updateend", () => {
    this.endOfStream();
    video.play();
    console.log(this.readyState); // ended
  });
  sourceBuffer.appendBuffer(buffer);
}

const load = document.querySelector("#load");
load.addEventListener("click", loadVideo);
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("MediaSource")}}
- {{domxref("SourceBufferList")}}

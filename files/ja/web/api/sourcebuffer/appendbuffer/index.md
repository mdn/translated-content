---
title: "SourceBuffer: appendBuffer() メソッド"
short-title: appendBuffer()
slug: Web/API/SourceBuffer/appendBuffer
l10n:
  sourceCommit: 141e307e3564907df8b6750e55ea609f73bb928f
---

{{APIRef("Media Source Extensions")}}{{AvailableInWorkers("window_and_dedicated")}}

{{domxref("SourceBuffer")}} インターフェイスの **`appendBuffer()`** メソッドは、{{jsxref("ArrayBuffer")}}、{{jsxref("TypedArray")}}、または {{jsxref("DataView")}} オブジェクトからのメディアセグメントデータを `SourceBuffer` に追加します。

## 構文

```js-nolint
appendBuffer(source)
```

### 引数

- `source`
  - : `SourceBuffer` に追加するメディアセグメントデータを格納した {{jsxref("ArrayBuffer")}}、{{jsxref("TypedArray")}}、または {{jsxref("DataView")}} オブジェクト。

### 返値

なし ({{jsxref("undefined")}})。

### 例外

- `InvalidStateError` {{domxref("DOMException")}}
  - : 次のいずれかの場合に発生します。
    - `SourceBuffer` オブジェクトの `updating` 属性が `true` です。以前の追加、更新、削除操作が（`updateend` イベントで示される）完了するまで待ってから、再度 `appendBuffer()` を呼び出す必要があります。
    - 親メディアソースの `sourceBuffers` 属性から `SourceBuffer` が削除されています。
    - `HTMLMediaElement` の `error` 属性が `null` ではありません。
- {{domxref("QuotaExceededError")}}
  - : バッファーがいっぱいで、これ以上データを追加できません。これは、`SourceBuffer` がブラウザー定義のバッファーデータ量の上限に達した場合に発生する可能性があります。

さらに、`updatestart` イベントが発生して `appendBuffer()` メソッドから制御が返された後にエラーが発生することがあります。例えば、バッファーに不正な形式のバイトが含まれていた場合です。この場合、この `SourceBuffer` インスタンスで `error` イベントが発生します。

## 例

### 基本的な使い方

次の例は、再生用の動画データを動画要素に追加する方法を示します。`MediaSource` が動画データを提供し、`SourceBuffer` がそのデータを追加します。この例では、動画セグメントデータを取得して `SourceBuffer` に追加し、完了時にストリームを終了します。

```js
const mediaSource = new MediaSource();
const video = document.querySelector("video");
video.src = URL.createObjectURL(mediaSource);

mediaSource.addEventListener("sourceopen", async () => {
  const sourceBuffer = mediaSource.addSourceBuffer(
    'video/mp4; codecs="avc1.42E01E, mp4a.40.2"',
  );

  const buffer = await fetch("/my-video-segment.mp4").then((res) =>
    res.arrayBuffer(),
  );
  sourceBuffer.appendBuffer(buffer);
  sourceBuffer.addEventListener("updateend", () => {
    if (mediaSource.readyState === "open") {
      mediaSource.endOfStream();
    }
  });
});
```

### エラー処理

次の例は、`appendBuffer()` の呼び出し時に発生する可能性のあるエラーを処理する方法を示します。

メソッドが同期的に発生させる例外を捕捉して処理するため、[`try...catch`](/ja/docs/Web/JavaScript/Reference/Statements/try...catch) ブロック内で `appendBuffer()` を呼び出します。また、`appendBuffer()` が制御を返した後、バッファーが非同期に更新されている間に発生するエラーを処理するために、`error` イベントを待ち受けます。

```js
sourceBuffer.addEventListener("error", (e) => {
  console.error("Error appending buffer:", e);
  // エラーを適切に処理する。例えば、ユーザーにメッセージを表示する、
  // 別のソースを試す、または再生を停止する。
});

try {
  sourceBuffer.appendBuffer(data);
} catch (e) {
  if (e.name === "InvalidStateError") {
    console.error(
      "InvalidStateError: The SourceBuffer is in an invalid state.",
    );
  } else if (e.name === "QuotaExceededError") {
    console.error("QuotaExceededError: The buffer is full.");
  } else {
    console.error("An unexpected error occurred:", e);
  }
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("MediaSource")}}
- {{domxref("SourceBufferList")}}

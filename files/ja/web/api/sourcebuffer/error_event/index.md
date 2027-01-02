---
title: "SourceBuffer: error イベント"
short-title: error
slug: Web/API/SourceBuffer/error_event
l10n:
  sourceCommit: d4f95d5a32920324e2502a556d8bdd9d7f446718
---

{{APIRef("Media Source Extensions")}}{{AvailableInWorkers("window_and_dedicated")}}

**`error`** は {{domxref("SourceBuffer")}} インターフェイスのイベントで、{{domxref("SourceBuffer.appendBuffer", "appendBuffer()")}} 操作の処理中にエラーが発生したときに発生します。これは例えば、追加するデータが想定された形式ではない場合、`SourceBuffer` が無効な状態にある場合、またはユーザーエージェントがデータを処理できない場合に発生する可能性があります。{{domxref("SourceBuffer.updating", "updating")}} プロパティは `true` から `false` に遷移します。このイベントは {{domxref("SourceBuffer.updateend_event", "updateend")}} イベントの前に発生します。

## 構文

{{domxref("EventTarget/addEventListener", "addEventListener()")}} でイベント名を使用します。

```js-nolint
addEventListener("error", (event) => { })
```

または、インターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#using_onevent_properties)に代入します。

```js-nolint
onerror = (event) => { }
```

## イベント型

一般的な {{domxref("Event")}}。

## 例

### appendBuffer() 中のエラー処理

この例は、`appendBuffer()` 操作中に発生したエラーを処理する方法を示します。

```js
const sourceBuffer = source.addSourceBuffer(mimeCodec);
sourceBuffer.addEventListener("error", () => {
  downloadStatus.textContent = "デコード中にエラーが発生";
});
sourceBuffer.addEventListener("update", () => {
  downloadStatus.textContent = "完了";
});
sourceBuffer.addEventListener("updateend", () => {
  source.endOfStream();
});
downloadStatus.textContent = "ダウンロード中...";
fetch(assetURL)
  .then((response) => response.arrayBuffer())
  .then((data) => {
    downloadStatus.textContent = "デコード中...";
    sourceBuffer.appendBuffer(data);
  });
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("SourceBuffer.appendBuffer()")}}
- {{domxref("SourceBuffer.remove()")}}

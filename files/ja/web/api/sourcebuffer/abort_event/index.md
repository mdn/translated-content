---
title: "SourceBuffer: abort イベント"
short-title: abort
slug: Web/API/SourceBuffer/abort_event
l10n:
  sourceCommit: d4f95d5a32920324e2502a556d8bdd9d7f446718
---

{{APIRef("Media Source Extensions")}}{{AvailableInWorkers("window_and_dedicated")}}

**`abort`** は {{domxref("SourceBuffer")}} インターフェイスのイベントで、{{domxref("SourceBuffer.abort()")}} または {{domxref("SourceBuffer.remove()")}} メソッドが {{domxref("SourceBuffer.appendBuffer()")}} アルゴリズムの実行中に呼び出されたため、バッファーの追加が中止されたときに発生します。{{domxref("SourceBuffer.updating", "updating")}} プロパティは `true` から `false` に遷移します。このイベントは {{domxref("SourceBuffer.updateend_event", "updateend")}} イベントの前に発生します。

## 構文

{{domxref("EventTarget/addEventListener", "addEventListener()")}} でイベント名を使用します。

```js-nolint
addEventListener("abort", (event) => { })
```

または、インターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#using_onevent_properties)に代入します。

```js-nolint
onabort = (event) => { }
```

## イベント型

一般的な {{domxref("Event")}}。

## 例

### 追加操作の中止

この例は、追加操作を中止し、`abort` イベントを処理する方法を示します。

```js
const sourceBuffer = source.addSourceBuffer(mimeCodec);
sourceBuffer.addEventListener("abort", () => {
  downloadStatus.textContent = "キャンセル済み";
});
sourceBuffer.addEventListener("update", () => {
  downloadStatus.textContent = "完了";
});
sourceBuffer.addEventListener("updateend", () => {
  source.endOfStream();
});
cancelButton.addEventListener("click", () => {
  if (sourceBuffer.updating) {
    sourceBuffer.abort();
  }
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

- {{domxref("SourceBuffer.abort()")}}

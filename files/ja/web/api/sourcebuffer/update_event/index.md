---
title: "SourceBuffer: update イベント"
short-title: update
slug: Web/API/SourceBuffer/update_event
l10n:
  sourceCommit: d4f95d5a32920324e2502a556d8bdd9d7f446718
---

{{APIRef("Media Source Extensions")}}{{AvailableInWorkers("window_and_dedicated")}}

**`update`** は {{domxref("SourceBuffer")}} インターフェイスのイベントで、{{domxref("SourceBuffer.appendBuffer", "appendBuffer()")}} または {{domxref("SourceBuffer.remove", "remove()")}} 操作が正常に完了したことを示します。{{domxref("SourceBuffer.updating", "updating")}} 属性は `true` から `false` に遷移します。このイベントは {{domxref("SourceBuffer.updateend_event", "updateend")}} イベントの前に発生します。

## 構文

{{domxref("EventTarget/addEventListener", "addEventListener()")}} でイベント名を使用します。

```js-nolint
addEventListener("update", (event) => { })
```

または、インターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#using_onevent_properties)に代入します。

```js-nolint
onupdate = (event) => { }
```

## イベント型

一般的な {{domxref("Event")}}。

## 例

### データの追加後の update イベントの処理

この例は、`appendBuffer()` 操作が正常に完了した後に `update` イベントを処理する方法を示します。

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

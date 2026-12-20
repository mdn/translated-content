---
title: "SourceBuffer: updatestart イベント"
short-title: updatestart
slug: Web/API/SourceBuffer/updatestart_event
l10n:
  sourceCommit: d4f95d5a32920324e2502a556d8bdd9d7f446718
---

{{APIRef("Media Source Extensions")}}{{AvailableInWorkers("window_and_dedicated")}}

**`updatestart`** は {{domxref("SourceBuffer")}} インターフェイスのイベントで、{{domxref("SourceBuffer.appendBuffer", "appendBuffer()")}} または {{domxref("SourceBuffer.remove", "remove()")}} 操作が開始したことを示します。{{domxref("SourceBuffer.updating", "updating")}} 属性は `false` から `true` に遷移します。

## 構文

{{domxref("EventTarget/addEventListener", "addEventListener()")}} でイベント名を使用します。

```js-nolint
addEventListener("updatestart", (event) => { })
```

または、インターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#using_onevent_properties)に代入します。

```js-nolint
onupdatestart = (event) => { }
```

## イベント型

一般的な {{domxref("Event")}}。

## 例

### updatestart イベントの待ち受け

```js
const sourceBuffer = source.addSourceBuffer(mimeCodec);
sourceBuffer.addEventListener("updatestart", () => {
  downloadStatus.textContent = "バッファーを変更中...";
});
sourceBuffer.addEventListener("updateend", () => {
  downloadStatus.textContent = "変更完了";
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("SourceBuffer.appendBuffer()")}}
- {{domxref("SourceBuffer.remove()")}}

---
title: "WorkerNavigator: mediaCapabilities プロパティ"
slug: Web/API/WorkerNavigator/mediaCapabilities
l10n:
  sourceCommit: 49f6e40b12be0d6d897d3dab09caafbc093f7677
---

{{APIRef("Media Capabilities API")}}{{AvailableInWorkers("worker")}}

**`mediaCapabilities`** は {{domxref("WorkerNavigator")}} インターフェイスの読み取り専用プロパティで、{{domxref("MediaCapabilities")}} オブジェクトを参照します。このオブジェクトは、指定された形式のデコードとエンコードの能力、および出力能力に関する情報を公開できます（[メディア能力 API](/ja/docs/Web/API/Media_Capabilities_API) で定義されています）。

## 値

{{domxref("MediaCapabilities")}} オブジェクトです。

## 例

```js
navigator.mediaCapabilities
  .decodingInfo({
    type: "file",
    audio: {
      contentType: "audio/mp3",
      channels: 2,
      bitrate: 132700,
      samplerate: 5200,
    },
  })
  .then((result) => {
    console.log(
      `この構成には対応して${result.supported ? "おり" : "おらず"}、`,
    );
    console.log(`円滑で${result.smooth ? "あり" : "なく"}、`);
    console.log(
      `電力効率に優れて${result.powerEfficient ? "います" : "いません"}。`,
    );
  });
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [メディア能力 API](/ja/docs/Web/API/Media_Capabilities_API)
- {{domxref("WorkerNavigator")}}

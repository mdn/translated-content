---
title: "Navigator: mediaCapabilities プロパティ"
short-title: mediaCapabilities
slug: Web/API/Navigator/mediaCapabilities
l10n:
  sourceCommit: 49f6e40b12be0d6d897d3dab09caafbc093f7677
---

{{APIRef("Media Capabilities API")}}

**`mediaCapabilities`** は {{domxref("Navigator")}} インターフェイスの読み取り専用プロパティで、{{domxref("MediaCapabilities")}} オブジェクトを参照します。このオブジェクトは、指定されたメディア形式のデコードとエンコードの能力、および出力能力に関する情報を公開できます。

## 値

{{domxref("MediaCapabilities")}} オブジェクト。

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
- {{domxref("Navigator")}}

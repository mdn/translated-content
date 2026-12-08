---
title: メディア能力 API
slug: Web/API/Media_Capabilities_API
l10n:
  sourceCommit: 962e1a50a206497b6fa012db88cf7c192136bc70
---

{{DefaultAPISidebar("Media Capabilities API")}}{{AvailableInWorkers}}

**メディア能力 API** を使用すると、開発者は端末のデコードおよびエンコード機能を調べることができます。メディアが対応しているか、再生がスムーズかつ電力効率が高いかなどの情報を公開します。

## 概念

動画および音声のコーデックは数えきれないほどあります。ブラウザーによって対応するメディア種別は異なり、新しいメディア種別は常に開発されています。メディア能力 API を使用すると、開発者はブラウザー、端末、OS の能力に応じて、ユーザーがそれぞれに最適なビットレートとストレージの節約を得られるようにできます。

端末がハードウェアまたはソフトウェアのデコードを使用するかによって、動画のデコードがスムーズで電力効率が高いか、再生の効率がどの程度かに影響があります。メディア能力 API を使用すると、開発者は対応するコーデックと、メディアファイルのスムーズさおよび電力効率の観点におけるパフォーマンスを判断できます。

メディア能力 API は、一般的なブラウザーの対応のみを扱い、パフォーマンスは扱わない {{DOMxref("MediaRecorder.isTypeSupported_static", "MediaRecorder.isTypeSupported()")}} や {{DOMxRef("HTMLMediaElement.canPlayType()")}} などの API より強力な機能を提供します。

動画または音声コンテンツのエンコードとデコードについて、対応状況、スムーズさ、電力効率をテストするには、{{DOMxRef("MediaCapabilities")}} インターフェイスの {{DOMxRef("MediaCapabilities.encodingInfo()","encodingInfo()")}} メソッドと {{DOMxRef("MediaCapabilities.decodingInfo()","decodingInfo()")}} メソッドを使用します。

## インターフェイス

- {{DOMxRef("MediaCapabilities")}}
  - : コーデック、プロファイル、解像度、ビットレートに基づき、端末、システム、ブラウザーのデコード能力に関する情報を提供します。この情報を使用して、ユーザーに最適なメディアストリームを提供し、再生がスムーズで電力効率が高いかを判断できます。

### その他のインターフェイスへの拡張

- {{domxref("Navigator.mediaCapabilities")}} {{readonlyinline}}
  - : 指定されたメディア形式と出力能力について、デコードおよびエンコード能力に関する情報を公開できる {{domxref("MediaCapabilities")}} オブジェクトです。
- {{DOMxRef("WorkerNavigator.mediaCapabilities")}} {{readonlyinline}}
  - : 指定されたメディア形式と出力能力について、デコードおよびエンコード能力に関する情報を公開できる {{domxref("MediaCapabilities")}} オブジェクトです。

## 例

### 音声ファイルの対応状況と予想パフォーマンスの検出

この例では、音声構成を定義し、ユーザーエージェントがそのメディア構成のデコードに対応しているか、およびスムーズさと電力効率の観点から良好に動作するかを確認します。

```js
if ("mediaCapabilities" in navigator) {
  const audioFileConfiguration = {
    type: "file",
    audio: {
      contentType: "audio/mp3",
      channels: 2,
      bitrate: 132700,
      samplerate: 5200,
    },
  };

  navigator.mediaCapabilities
    .decodingInfo(audioFileConfiguration)
    .then((result) => {
      console.log(
        `この構成には対応して${result.supported ? "おり" : "おらず"}、`,
      );
      console.log(`円滑で${result.smooth ? "あり" : "なく"}、`);
      console.log(
        `電力効率に優れて${result.powerEfficient ? "います" : "いません"}。`,
      );
    })
    .catch(() => {
      console.log(`decodingInfo のエラー: ${contentType}`);
    });
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [HTMLMediaElement](/ja/docs/Web/API/HTMLMediaElement) のメソッド [canPlayType()](/ja/docs/Web/API/HTMLMediaElement/canPlayType)
- [MediaSource](/ja/docs/Web/API/MediaSource) のメソッド [isTypeSupported()](/ja/docs/Web/API/MediaSource/isTypeSupported_static)
- [メディア能力 API の使用](/ja/docs/Web/API/Media_Capabilities_API/Using_the_Media_Capabilities_API)

---
title: "Navigator: requestMediaKeySystemAccess() メソッド"
short-title: requestMediaKeySystemAccess()
slug: Web/API/Navigator/requestMediaKeySystemAccess
l10n:
  sourceCommit: e1e7e2ac2cb1e40293c32c24bc0667905e9a7a04
---

{{APIRef("Encrypted Media Extensions")}}{{SecureContext_Header}}

**`requestMediaKeySystemAccess()`** は {{domxref("Navigator")}} インターフェイスのメソッドで、特定のメディアキーシステムにアクセスするために使用できる {{domxref("MediaKeySystemAccess")}} オブジェクトを提供する {{jsxref("Promise")}} を返します。このメディアキーシステムは、メディアストリームを復号するためのキーの作成にも使用できます。

このメソッドは、ウェブで暗号化されたメディアおよび DRM 保護された動画を使用できるようにする [Encrypted Media Extensions API](/ja/docs/Web/API/Encrypted_Media_Extensions_API) の一部です。

このメソッドは、システムリソースへのアクセス許可を求めるなど、ユーザーに表示される影響を与える可能性があります。
そのため、`requestMediaKeySystemAccess()` を呼び出すタイミングを決定する際には考慮してください。これらのリクエストが不便なタイミングで発生することを避ける必要があります。
原則として、この関数は、返された {{domxref("MediaKeySystemAccess")}} オブジェクトの {{domxref("MediaKeySystemAccess.createMediaKeys", "createMediaKeys()")}} メソッドを呼び出して {{domxref("MediaKeys")}} オブジェクトを作成・使用する時期になった場合にのみ呼び出すべきです。

## 構文

```js-nolint
requestMediaKeySystemAccess(keySystem, supportedConfigurations)
```

### 引数

- `keySystem`
  - : キーシステムを識別する文字列です。
    例えば `com.example.some-system` または `org.w3.clearkey` です。
- `supportedConfigurations`
  - : {{domxref("MediaKeySystemAccess.getConfiguration")}} が返すオブジェクトに準拠するオブジェクトの空でない {{jsxref("Array")}}。
    満たせる構成を持つ最初の要素が使用されます。

    各オブジェクトは、以下のプロパティを持つことがあります。

    > [!NOTE]
    > `videoCapabilities` または `audioCapabilities` のいずれかは空にできますが、両方を空にすることはできません。
    - `label` {{optional_inline}}
      - : 構成の任意のラベルです。デフォルトは `""`です。
        このラベルは、{{domxref("MediaKeySystemAccess.getConfiguration")}} を使用して取得された構成で保持されます。
    - `initDataTypes`
      - : 対応している初期化データ形式のデータ型名を示す文字列の配列です（デフォルトは空配列）。
        これらの名前には、[Encrypted Media Extensions Initialization Data Format Registry](https://w3c.github.io/encrypted-media/format-registry/initdata/) で定義されている `"cenc"`、`"keyids"`、`"webm"` などがあります。
    - `audioCapabilities`
      - : 対応している音声機能の配列です。
        配列が空の場合、そのコンテンツ種別は音声機能に対応していません。

        配列内の各オブジェクトは、以下のプロパティを持ちます。
        - `contentType`
          - : メディアリソースのメディア MIME タイプを示す文字列です。例えば `"audio/mp4;codecs=\"mp4a.40.2\"` です。
            空文字列は無効であり、MIME タイプの定義に `codecs` などの引数が含まれる場合は、それらも含めなければなりません。
        - `encryptionScheme`
          - : コンテンツ種別に関連付けられた暗号化方式です。例えば `cenc`、`cbcs`、`cbcs-1-9` です。
            この値はアプリケーションで設定する必要があります（デフォルトは `null`で、任意の暗号化方式を使用できることを示します）。
        - `robustness`
          - : コンテンツ種別に関連付けられた堅牢性レベルです。
            空文字列は、コンテンツ種別を復号およびデコードするための能力がいずれでもよいことを示します。

    - `videoCapabilities`
      - : 対応している動画機能の配列です。
        配列内のオブジェクトは `audioCapabilities` と同じ形式です。

    - `distinctiveIdentifier`
      - : 実装が、この構成から作成されたオブジェクトに関連する操作で「識別用識別子」（または識別用永続識別子）を使用できるかどうかを示す文字列です。
        許可されている値は次のとおりです。
        - `required`
          - : 返されたオブジェクトはこの機能に対応しなければなりません。
        - `optional`
          - : 返されたオブジェクトはこの機能に対応する場合があります。
            これがデフォルトです。
        - `not-allowed`
          - : 返されたオブジェクトはこの機能に対応または使用してはなりません。

    - `persistentState`
      - : 返されたオブジェクトがセッションデータやその他の種類の状態を永続化できる必要があるかどうかを示す文字列です。
        値は `distinctiveIdentifier` と同じで、意味も同じです。`required`、`optional`（デフォルト）、`not-allowed`です。
        永続状態が許可されていない場合は、"temporary" セッションのみ作成できます。

    - `sessionTypes`
      - : 対応しなければならないセッション種別を示す文字列の配列です。
        許可されている値は次のとおりです。
        - `temporary`
          - : ライセンス、キー、セッションに関連する記録やデータが永続化されないセッションです。
            アプリケーションは、このような保存領域を管理する必要はありません。
            実装はこのオプションに対応しなければならず、これはデフォルトです。
        - `persistent-license`
          - : ライセンス（および場合によってはセッションに関連するその他のデータ）が永続化されるセッションです。
            ライセンスが破棄された後も、ライセンスと関連付けられたキーの記録が残り、それらのライセンスとキーがクライアントで使用できなくなったことを証明します。

### 返値

`keySystem` と `supportedConfigurations` で説明されているメディアキーシステムの構成を表す {{domxref("MediaKeySystemAccess")}} オブジェクトで履行される {{jsxref("Promise")}}。

### 例外

エラーが発生した場合、返された {{jsxref("Promise")}} は、発生したエラーの種類を示す名前を持つ {{domxref("DOMException")}} で拒否されます。

- `NotSupportedError` {{domxref("DOMException")}}
  - : 指定された `keySystem` がプラットフォームまたはブラウザーで対応していないか、`supportedConfigurations` で指定された構成のどれも満たせない場合です（例えば、`contentType`で指定された `codecs` が利用できない場合）。
- `SecurityError` {{domxref("DOMException")}}
  - : [`Permissions-Policy: encrypted-media`](/ja/docs/Web/HTTP/Reference/Headers/Permissions-Policy/encrypted-media) により、この機能の使用がブロックされました。
- {{jsxref("TypeError")}}
  - : `keySystem` が空文字列、または `supportedConfigurations` 配列が空の場合です。

## 例

以下の例は、キーシステムと構成を指定して `requestMediaKeySystemAccess()` を使用する方法を示しています。

```js
const clearKeyOptions = [
  {
    initDataTypes: ["keyids", "webm"],
    audioCapabilities: [
      { contentType: 'audio/webm; codecs="opus"' },
      { contentType: 'audio/webm; codecs="vorbis"' },
    ],
    videoCapabilities: [
      { contentType: 'video/webm; codecs="vp9"' },
      { contentType: 'video/webm; codecs="vp8"' },
    ],
  },
];

navigator
  .requestMediaKeySystemAccess("org.w3.clearkey", clearKeyOptions)
  .then((keySystemAccess) => {
    /* アクセスを使用してキーを作成 */
  });
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Encrypted Media Extensions API](/ja/docs/Web/API/Encrypted_Media_Extensions_API)
- [メディアキャプチャとストリーム API](/ja/docs/Web/API/Media_Capture_and_Streams_API)
- [WebRTC API](/ja/docs/Web/API/WebRTC_API)
- {{domxref("MediaCapabilities.decodingInfo()")}}

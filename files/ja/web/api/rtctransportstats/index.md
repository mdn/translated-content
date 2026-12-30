---
title: RTCTransportStats
slug: Web/API/RTCTransportStats
l10n:
  sourceCommit: 6397f5a304fc4f2a470d73dba9937ea1aabc1229
---

{{APIRef("WebRTC")}}

**`RTCTransportStats`** 辞書は、[WebRTC API](/ja/docs/Web/API/WebRTC_API) において、特定の候補ペアで使用されるトランスポート ({{domxref("RTCDtlsTransport")}} とその下層の {{domxref("RTCIceTransport")}}) に関する情報を提供します。

BUNDLE 機能は、ネゴシエーションで複数の SDP メディア記述により記述されたメディアの送受信に単一のトランスポートを使用できるようにする SDP 拡張です。
リモートエンドポイントがこの機能を認識している場合、ネゴシエーションの完了時に、すべての {{domxref("MediaStreamTrack")}} とデータチャネルが単一のトランスポートに束ねられます。
現在のブラウザーではこの方法が使用されますが、BUNDLE に対応していない古いエンドポイントに接続する場合は、メディアごとに別個のトランスポートが使用されることがあります。
ネゴシエーションで使用するポリシーは、[`RTCPeerConnection` コンストラクター](/ja/docs/Web/API/RTCPeerConnection/RTCPeerConnection)で構成します。

これらの統計情報は、{{domxref("RTCPeerConnection.getStats()")}} が返す {{domxref("RTCStatsReport")}} を反復処理し、[`type`](/ja/docs/Web/API/RTCTransportStats/type) が `transport` のレポートを見つけることで取得できます。

## インスタンスプロパティ

- {{domxref("RTCTransportStats.bytesReceived", "bytesReceived")}} {{optional_inline}}
  - : このトランスポートで受信した本体バイト数の合計です（ヘッダー、パディング、ICE 接続性チェックを含まない受信バイト数）。
- {{domxref("RTCTransportStats.bytesSent", "bytesSent")}} {{optional_inline}}
  - : このトランスポートで送信した本体バイト数の合計です（ヘッダー、パディング、ICE 接続性チェックを含まない送信バイト数）。
- {{domxref("RTCTransportStats.dtlsCipher", "dtlsCipher")}} {{optional_inline}}
  - : DTLS トランスポートに使用される暗号スイート名を示す文字列です。例えば `TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256` などです。
- {{domxref("RTCTransportStats.dtlsRole", "dtlsRole")}} {{optional_inline}}
  - : 関連付けられた {{domxref("RTCPeerConnection")}} の DTLS ロールを示す文字列です。
    設定可能な値は `client`、`server`、`unknown`（DTLS ネゴシエーション開始前）です。
- {{domxref("RTCTransportStats.dtlsState", "dtlsState")}}
  - : 下層の {{domxref("RTCDtlsTransport")}} の現在の {{domxref("RTCDtlsTransport.state","state")}} を示す文字列です。
    設定可能な値は `new`、`connecting`、`connected`、`closed`、`failed` です。
- {{domxref("RTCTransportStats.iceLocalUsernameFragment", "iceLocalUsernameFragment")}} {{optional_inline}}
  - : このトランスポートが管理する ICE インタラクションセッションを一意に識別するローカルユーザー名の断片を示す文字列です。
- {{domxref("RTCTransportStats.iceRole", "iceRole")}} {{optional_inline}}
  - : 下層の {{domxref("RTCIceTransport")}} の ICE [`role`](/ja/docs/Web/API/RTCIceTransport/role) を示す文字列です。
    設定可能な値は `controlled`、`controlling`、`unknown` です。
- {{domxref("RTCTransportStats.iceState", "iceState")}} {{optional_inline}}
  - : 下層の {{domxref("RTCIceTransport")}} の現在の {{domxref("RTCIceTransport.state","state")}} を示す文字列です。
    設定可能な値は `new`、`checking`、`connected`、`completed`、`disconnected`、`failed`、`closed` です。
- {{domxref("RTCTransportStats.localCertificateId", "localCertificateId")}} {{optional_inline}}
  - : このトランスポートが使用するローカル証明書の ID を格納する文字列です。
    DTLS トランスポートにのみ存在し、DTLS ネゴシエーション後に存在します。
- {{domxref("RTCTransportStats.packetsReceived", "packetsReceived")}} {{optional_inline}}
  - : このトランスポートで受信したパケットの総数です。
- {{domxref("RTCTransportStats.packetsSent", "packetsSent")}} {{optional_inline}}
  - : このトランスポートで送信したパケットの総数です。
- {{domxref("RTCTransportStats.remoteCertificateId", "remoteCertificateId")}} {{optional_inline}}
  - : このトランスポートが使用するリモート証明書の ID を格納する文字列です。
    DTLS トランスポートにのみ存在し、DTLS ネゴシエーション後に存在します。
- {{domxref("RTCTransportStats.selectedCandidatePairChanges", "selectedCandidatePairChanges")}} {{optional_inline}}
  - : このトランスポートで選択された候補ペアが変更された回数です。
    値は最初はゼロで、候補ペアが選択または失われるたびに増加します。
- {{domxref("RTCTransportStats.selectedCandidatePairId", "selectedCandidatePairId")}} {{optional_inline}}
  - : このトランスポートに関連付けられた {{domxref("RTCIceCandidatePairStats")}} を生成するために調査されたオブジェクトの一意の識別子を格納する文字列です。
- {{domxref("RTCTransportStats.srtpCipher", "srtpCipher")}} {{optional_inline}}
  - : [Secure Real-time Transport Protocol (SRTP)](/ja/docs/Glossary/RTP) トランスポートに使用される保護プロファイルの説明的な名前を示す文字列です。
- {{domxref("RTCTransportStats.tlsVersion", "tlsVersion")}} {{optional_inline}}
  - : ネゴシエートされた TLS バージョンを格納する文字列です。
    DTLS トランスポートにのみ存在し、DTLS ネゴシエーション後に存在します。

### 共通インスタンスプロパティ

以下のプロパティは、すべての WebRTC 統計オブジェクトに共通です。

<!-- RTCStats -->

- {{domxref("RTCTransportStats.id", "id")}}
  - : この統計セットの生成対象となる監視中のオブジェクトを一意に識別する文字列です。
- {{domxref("RTCTransportStats.timestamp", "timestamp")}}
  - : この統計オブジェクトのサンプルが取得された時刻を示す {{domxref("DOMHighResTimeStamp")}} オブジェクトです。
- {{domxref("RTCTransportStats.type", "type")}}
  - : オブジェクトが含む統計の種類を示す、値が `"transport"` の文字列です。

## 例

この例は、トランスポート統計を返す関数を示しています。統計が提供されない場合は `null` を返します。

この関数は、{{domxref("RTCPeerConnection.getStats()")}} の呼び出しの結果を待ち、返された {{domxref("RTCStatsReport")}} を反復処理して、型が `"transport"` の統計だけを取得します。
それからレポート内のデータを使用して、統計または `null` を返します。

```js
async function getTransportStats(peerConnection) {
  const stats = await peerConnection.getStats();

  for (const report of stats.values()) {
    if (report.type === "transport") {
      return report;
    }
  }

  return null;
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

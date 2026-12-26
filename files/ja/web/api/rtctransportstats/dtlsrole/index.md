---
title: "RTCTransportStats: dtlsRole プロパティ"
short-title: dtlsRole
slug: Web/API/RTCTransportStats/dtlsRole
l10n:
  sourceCommit: 361dd9caf4ac5db8a73cc33e4d8ee43fa2e35fcc
---

{{APIRef("WebRTC")}}

**`dtlsRole`** は、{{domxref("RTCTransportStats")}} 辞書のプロパティで、DTLS ネゴシエーションにおける関連付けられた {{domxref("RTCPeerConnection")}} の役割を示す文字列です。

具体的には、サーバーのように接続を待ち受けたか、クライアントのように接続を開始したか、またはネゴシエーションがまだ開始されていないかを示します。

## 値

DTLS の役割を示す文字列です。
値は次のいずれかです。

- `client`
  - : ピアが DTLS ハンドシェイクを開始しました。
- `server`
  - : ピアが DTLS ハンドシェイクを待ち受けました。
- `unknown`
  - : DTLS ネゴシエーションが開始されていません。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

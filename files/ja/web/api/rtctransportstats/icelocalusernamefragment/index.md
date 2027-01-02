---
title: "RTCTransportStats: iceLocalUsernameFragment プロパティ"
short-title: iceLocalUsernameFragment
slug: Web/API/RTCTransportStats/iceLocalUsernameFragment
l10n:
  sourceCommit: 361dd9caf4ac5db8a73cc33e4d8ee43fa2e35fcc
---

{{APIRef("WebRTC")}}

**`iceLocalUsernameFragment`** は、{{domxref("RTCTransportStats")}} 辞書のプロパティで、このトランスポートが管理する ICE インタラクションセッションを一意に識別するローカルユーザー名フラグメント（`ufrag` または `ice-ufrag`）を示す文字列です。

同じユーザー名フラグメントが、STUN サーバーとの通信におけるセッションの識別にも使用されます。

このプロパティの値は、対応するローカルの {{domxref("RTCIceCandidate.usernameFragment")}} プロパティと同じです。
ICE 再起動などで接続が再ネゴシエーションされた場合、または {{domxref("RTCPeerConnection.setLocalDescription()")}} が呼び出された場合に値が変わります。

## 値

トランスポート上で進行中の ICE セッションを一意に識別するユーザー名フラグメントを含む文字列です。

文字列の長さは最大 256 文字で、デフォルト値はありません。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

---
title: "RTCTransportStats: iceRole プロパティ"
short-title: iceRole
slug: Web/API/RTCTransportStats/iceRole
l10n:
  sourceCommit: 361dd9caf4ac5db8a73cc33e4d8ee43fa2e35fcc
---

{{APIRef("WebRTC")}}

**`iceRole`** は、{{domxref("RTCTransportStats")}} 辞書のプロパティで、このトランスポートが担う ICE の役割（制御側エージェント、または制御される側のエージェント）を示す文字列です。

この値は、下層の {{domxref("RTCDtlsTransport.iceTransport")}} の {{domxref("RTCIceTransport.role")}} プロパティと同じです。

## 値

`controlled`、`controlling`、`unknown` のいずれかの値をとる文字列です。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

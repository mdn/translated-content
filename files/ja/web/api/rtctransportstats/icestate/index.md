---
title: "RTCTransportStats: iceState プロパティ"
short-title: iceState
slug: Web/API/RTCTransportStats/iceState
l10n:
  sourceCommit: 361dd9caf4ac5db8a73cc33e4d8ee43fa2e35fcc
---

{{APIRef("WebRTC")}}

**`iceState`** は、{{domxref("RTCTransportStats")}} 辞書のプロパティで、下層の {{domxref("RTCIceTransport")}} の現在の ICE 状態を示す文字列です。

この値は、対応する {{domxref("RTCIceTransport.state")}} プロパティと同じです。

## 値

`new`、`checking`、`connected`、`completed`、`disconnected`、`failed`、`closed` のいずれかの値をとる文字列です。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

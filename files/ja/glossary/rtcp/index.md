---
title: RTCP (RTP Control Protocol)
slug: Glossary/RTCP
l10n:
  sourceCommit: 2547f622337d6cbf8c3794776b17ed377d6aad57
---

**RTP Control Protocol**（**RTCP**）は、{{Glossary("RTP")}} プロトコルのパートナーです。RTCP は、RTP メディアストリーミングセッションに関する制御情報と統計情報を提供するために使用されます。

これにより、基盤となるパケット配信層を使って RTCP 信号と RTP およびメディアコンテンツの両方を伝送しながら、制御パケットと統計パケットをメディアストリーミングから論理的・機能的に分離できます。

RTCP は、データパケットの伝送に使用されているのと同じ仕組みを使って、RTP セッションのすべての参加者に制御パケットを定期的に送信します。基盤となるプロトコルはデータパケットと制御パケットの多重化を処理し、パケットの種類ごとに別々のネットワークポートを使用する場合があります。

## 関連情報

- [Real-time Transport Protocol の概要](/ja/docs/Web/API/WebRTC_API/Intro_to_RTP)
- Wikipedia の [RTP Control Protocol](https://en.wikipedia.org/wiki/RTP_Control_Protocol)
- {{RFC(3550, "RFC 3550 Section 6", 6)}}

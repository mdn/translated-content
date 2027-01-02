---
title: RTP (Real-time Transport Protocol) and SRTP (Secure RTP)
slug: Glossary/RTP
l10n:
  sourceCommit: a516a9818e8cef06c626d436ee1d73fc6d87ec51
---

**Real-time Transport Protocol**（**RTP**）は、さまざまなメディア（音声、映像）をあるエンドポイントから別のエンドポイントへリアルタイムに伝送する方法を記述したネットワークプロトコルです。RTP は、動画ストリーミングアプリケーション、Skype のような IP 電話、会議技術に適しています。

RTP のセキュア版である **SRTP** は [WebRTC](/ja/docs/Web/API/WebRTC_API) で使用されており、暗号化と認証を用いて、サービス拒否攻撃やセキュリティ侵害のリスクを最小限に抑えます。

RTP が単独で使用されることはまれで、代わりに {{glossary("RTSP")}} や {{glossary("SDP")}} などの他のプロトコルと組み合わせて使用されます。

## 関連情報

- [Real-time Transport Protocol の概要](/ja/docs/Web/API/WebRTC_API/Intro_to_RTP)
- Wikipedia の [RTP](https://en.wikipedia.org/wiki/Real-time_Transport_Protocol)
- {{RFC(3550)}}（プロトコルの動作を正確に規定した文書の一つ）

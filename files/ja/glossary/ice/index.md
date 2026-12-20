---
title: ICE
slug: Glossary/ICE
l10n:
  sourceCommit: 2547f622337d6cbf8c3794776b17ed377d6aad57
---

**ICE** (_Interactive Connectivity Establishment_) は {{glossary("WebRTC")}} などで、ネットワークトポロジーに関係なく 2 つのピアを接続するために使用されるフレームワークです（通常は音声や動画のチャットに使用します）。このプロトコルを使用すると、2 つのピアはそれぞれ {{glossary("NAT")}} を使用してローカルネットワーク上のほかの端末とグローバル IP アドレスを共有していても、相互に接続先を見つけて接続を確立できます。

フレームワークのアルゴリズムは、2 つのピアを接続する待ち時間が最短の経路を探し、以下の選択肢を順番に試します。

1. 直接 UDP 接続（この場合のみ、ピアのネットワーク側アドレスを検出するために {{glossary("STUN")}} サーバーを使用します）
2. HTTP ポート経由の直接 TCP 接続
3. HTTPS ポート経由の直接 TCP 接続
4. リレー/{{glossary("TURN")}} サーバー経由の間接接続（直接接続が失敗した場合、例えば、ピアが NAT 越えをブロックするファイアウォールの背後にある場合など）

## 関連情報

- [WebRTC](/ja/docs/Web/API/WebRTC_API)、ICE を使用する主要なウェブ関連プロトコル
- [WebRTC プロトコル](/ja/docs/Web/API/WebRTC_API/Protocols)
- {{rfc("8445")}}、ICE の IETF 仕様書<sup>(英語)</sup>
- {{domxref("RTCIceCandidate")}}、ICE 候補を表すインターフェイス

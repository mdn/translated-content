---
title: Jitter (ジッター)
slug: Glossary/Jitter
l10n:
  sourceCommit: 9dd28ca3964213e0564c80db0a7c39d8ad73ed72
---

**ジッター** (Jitter) は、コンピューターネットワークにおいて[パケット遅延変動](https://en.wikipedia.org/wiki/Packet_delay_variation)を指す用語で、パケットが宛先に到着する間隔のばらつきのことです。

「ジッターが大きい」とは、パケットの到着間隔が大きく変動している状態を示します。原因としては、ネットワークの混雑、パケットロス、ストリーム内のパケットが異なる経路を通ることなどが挙げられます。ジッターが大きいと、音声・映像ストリーミングやオンラインゲームなどのリアルタイムウェブアプリケーションの性能が大きく低下します。

## ジッターバッファー

WebRTC などのネットワークプロトコルやアプリケーションは、パケット遅延変動の影響を抑えるために「ジッターバッファー」を使用します。ジッターバッファーは、到着したパケットを一時的に蓄え、一定の同期した間隔で送り出します。また、前方誤り訂正による破損したパケットの修復、欠けたパケットの再要求、[欠けたパケットを隠すための音声サンプルの挿入](https://en.wikipedia.org/wiki/Packet_loss_concealment)、サンプル再生の減速や加速なども行われます。この処理によりパケットの到着時刻が平滑化され、リアルタイムの音声や映像をより安定して再生できます。

## 関連情報

- [How WebRTC's NetEQ Jitter Buffer Provides Smooth Audio](https://webrtchacks.com/how-webrtcs-neteq-jitter-buffer-provides-smooth-audio/#post-4560-_mv3ivinthkf5) (webrtchacks.com, June 2025)

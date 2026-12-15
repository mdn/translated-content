---
title: Round Trip Time (ラウンドトリップタイム)
slug: Glossary/Round_Trip_Time
l10n:
  sourceCommit: f796ce2e42e778743c5e961135cf4841d8a9b7c4
---

**ラウンドトリップタイム** (**RTT**) とは、データパケットを宛先に送信するのにかかる時間と、そのパケットの確認応答が発信元に戻ってくるのにかかる時間の合計です。ネットワークとサーバー間の RTT は、`ping` コマンドを使用して測定できます。

```bash
ping example.com
```

次のような出力が得られます。

```plain
PING example.com (216.58.194.174): 56 data bytes
64 bytes from 216.58.194.174: icmp_seq=0 ttl=55 time=25.050 ms
64 bytes from 216.58.194.174: icmp_seq=1 ttl=55 time=23.781 ms
64 bytes from 216.58.194.174: icmp_seq=2 ttl=55 time=24.287 ms
64 bytes from 216.58.194.174: icmp_seq=3 ttl=55 time=34.904 ms
64 bytes from 216.58.194.174: icmp_seq=4 ttl=55 time=26.119 ms
--- example.com ping statistics ---
5 packets transmitted, 5 packets received, 0.0% packet loss
round-trip min/avg/max/stddev = 23.781/26.828/34.904/4.114 ms
```

上の例では、最終行に平均ラウンドトリップタイムが 26.8ms と表示されています。

## 関連情報

- 関連する用語集項目:
  - {{Glossary("Time to First Byte", "最初のバイトまでの時間")}} (TTFB)
  - {{Glossary("Latency", "レイテンシー")}}

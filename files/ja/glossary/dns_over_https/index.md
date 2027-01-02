---
title: DNS over HTTPS (DoH)
slug: Glossary/DNS_over_HTTPS
l10n:
  sourceCommit: d16bfe6576f65ef78054220783d97fb49194231c
---

**DNS over HTTPS** (**DoH**) は、暗号化された {{Glossary("HTTPS")}} 接続上で {{Glossary("DNS")}} の名前解決を行うためのプロトコルです。クエリーと応答を平文で送る代わりに、DoH はそれらを HTTPS リクエストに含めて運びます。そのため、経路上の第三者が、クライアントが検索するドメイン名を読み取ったり改ざんしたりすることを防ぎます。

従来の DNS トラフィックは暗号化されていないため、ネットワーク事業者やその他の観測者は、ユーザーが解決するホスト名を見たり、応答を改ざんしたりできます。DoH はこのトラフィックを暗号化し、標準の HTTPS ポート (443) を再利用することで、名前解決のプライバシーと完全性を向上させ、DNS クエリーを他のウェブトラフィックから区別しにくくします。

## 関連情報

- {{RFC(8484, "DNS Queries over HTTPS (DoH)")}}
- [DNS over HTTPS](https://ja.wikipedia.org/wiki/DNS_over_HTTPS) (Wikipedia)
- 関連する用語集の用語:
  - {{glossary("DNS")}}
  - {{glossary("HTTPS")}}
  - {{glossary("TLS")}}

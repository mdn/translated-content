---
title: HSTS
slug: Glossary/HSTS
l10n:
  sourceCommit: 2547f622337d6cbf8c3794776b17ed377d6aad57
---

**HTTP Strict Transport Security** を使用すると、ウェブサイトはブラウザーに、HTTP でサイトを決して読み込まず、HTTP でサイトにアクセスしようとするすべての試みを HTTPS リクエストに自動的に変換するよう伝えることができます。これは、サーバーがリソースとともに送信する 1 つの HTTP ヘッダー {{HTTPHeader("Strict-Transport-Security")}} で構成されます。

つまり、URL のプロトコルを HTTP から HTTPS に変更しても問題なく機能し、より安全であることをブラウザーに伝え、その変更をすべてのリクエストに適用するよう求めます。

## 関連情報

- {{HTTPHeader("Strict-Transport-Security")}}
- [HTTP Strict Transport Security 早見表](https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Strict_Transport_Security_Cheat_Sheet.html)<sup>(英語)</sup> (OWASP)
- Wikipedia 上の [HTTP Strict Transport Security](https://ja.wikipedia.org/wiki/HTTP_Strict_Transport_Security)

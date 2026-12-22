---
title: HMAC
slug: Glossary/HMAC
l10n:
  sourceCommit: 2547f622337d6cbf8c3794776b17ed377d6aad57
---

**ハッシュベースのメッセージ認証コード** (_HMAC_) は、{{Glossary("cryptography", "暗号技術")}}を用いてメッセージを認証する仕組みです。

どのような種類の{{Glossary("Hash function", "暗号学的ハッシュ関数")}}も使用できます。その強度は、基盤となるハッシュ関数と選択した秘密鍵に依存します。この組み合わせによる HMAC 検証{{Glossary("Algorithm", "アルゴリズム")}}は、HMAC-SHA2 などの複合名で知られています。

HMAC は、完全性と認証の両方を保証するために使用されます。

## 関連情報

- [HMAC](https://ja.wikipedia.org/wiki/HMAC)（ウィキペディア）
- [RFC 2104](https://datatracker.ietf.org/doc/html/rfc2104)<sup>(英語)</sup>（IETF）

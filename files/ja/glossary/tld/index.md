---
title: TLD (トップレベルドメイン)
slug: Glossary/TLD
l10n:
  sourceCommit: 2547f622337d6cbf8c3794776b17ed377d6aad57
---

TLD（トップレベルドメイン）とは、インターネットの階層的な {{Glossary("DNS")}}（ドメインネームシステム）において最上位に位置する{{Glossary("domain", "ドメイン")}}です。TLD は{{Glossary("domain name", "ドメイン名")}}の最後の要素です。例えば、`developer.mozilla.org` の `org` が該当します。

{{Glossary("ICANN")}} (Internet Corporation for Assigned Names and Numbers) は、各 TLD を管理する組織を指定します。管理組織の方針がどれほど厳格かによっては、TLD がウェブサイトの目的、所有者、または国籍を示す手がかりになることがあります。

次のインターネットアドレスを例に考えてみましょう: `https://developer.mozilla.org`
ここで、`org` は TLD、`mozilla.org` は第 2 レベルドメイン名、`developer` はサブドメイン名です。これらをすべて合わせたものが完全修飾ドメイン名です。さらに `https://` を付けると、完全な URL になります。

現在、{{Glossary("IANA")}} はトップレベルドメインを次の種類に分類しています。

- 国別コードトップレベルドメイン (ccTLD)
  - : 国や地域向けに設定された 2 文字のドメインです。例えば、米国の _.us_ です。
- 国際化国別コードトップレベルドメイン (IDN ccTLD)
  - : ラテン文字以外の文字体系（アラビア文字や漢字など）で表される ccTLD です。
- 汎用トップレベルドメイン (gTLD)
  - : 3 文字以上のトップレベルドメインです。
- 非スポンサー型トップレベルドメイン
  - : ICANN の手続きを通じて定められた、インターネットコミュニティ全体に適用されるポリシーに従って直接運用されるドメインです。例えば、"com" や "edu" です。
- スポンサー型トップレベルドメイン (sTLD)
  - : 民間組織が提案して後援するドメインです。これらの組織は、コミュニティのテーマに基づいて、申請者が TLD を利用する資格を満たすかどうかを判断します。
- インフラストラクチャトップレベルドメイン
  - : このグループは、{{Glossary("ARPA", "Address and Routing Parameter Area")}} (ARPA) という 1 つのドメインで構成されます。

## 関連情報

- [トップレベルドメイン](https://ja.wikipedia.org/wiki/トップレベルドメイン)（ウィキペディア）
- [トップレベルドメインの一覧](https://www.iana.org/domains/root/db)<sup>(英語)</sup>

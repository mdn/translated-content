---
title: Want-Content-Digest ヘッダー
short-title: Want-Content-Digest
slug: Web/HTTP/Reference/Headers/Want-Content-Digest
l10n:
  sourceCommit: 5ea23b22929815583ac57f4cb69fcb61321cdce1
---

HTTP の **`Want-Content-Digest`** {{glossary("request header", "リクエストヘッダー")}}および{{glossary("response header", "レスポンスヘッダー")}}は、受信者に対して、リクエスト URI と表現メタデータに関連付けられたメッセージで {{HTTPHeader("Content-Digest")}} 完全性ヘッダーを送信してほしいという優先設定を示します。

このヘッダーには、受信者が後続のメッセージで使用できるハッシュアルゴリズムの優先設定が含まれます。
この優先設定はヒントとしてのみ機能し、受信者はアルゴリズムの選択、あるいは完全性ヘッダーそのものを無視することもできます。

一部の実装では、前のメッセージで `Want-Content-Digest` ヘッダーを要求することなく、要求されていない `Content-Digest` ヘッダーを送信する場合があります。

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">ヘッダー種別</th>
      <td>{{Glossary("Request header", "リクエストヘッダー")}}, {{Glossary("Response header", "レスポンスヘッダー")}}, {{Glossary("Representation header", "表現ヘッダー")}}</td>
    </tr>
    <tr>
      <th scope="row">{{Glossary("Forbidden request header", "禁止リクエストヘッダー")}}</th>
      <td>いいえ</td>
    </tr>
  </tbody>
</table>

## 構文

```http
Want-Content-Digest: <algorithm>=<preference>
Want-Content-Digest: <algorithm>=<preference>, …, <algorithmN>=<preferenceN>
```

## ディレクティブ

- `<algorithm>`
  - : メッセージコンテンツのダイジェストを作成するために要求するアルゴリズムです。
    登録済みのダイジェストアルゴリズムのうち、安全とみなされるのは `sha-512` と `sha-256` の 2 つだけです。
    安全でない（レガシーな）登録済みダイジェストアルゴリズムは、`md5`、`sha` (SHA-1)、`unixsum`、`unixcksum`、`adler` (ADLER32)、`crc32c` です。
- `<preference>`
  - : 0 から 10 までの整数で、`0` は「受け入れ不可」を意味し、`1` から `10` までの値は昇順で相対的な重み付け優先設定を表します。
    仕様の以前の草案とは異なり、重み付けは `q` [品質値](/ja/docs/Glossary/Quality_values)では宣言されません。

## 例

### リクエストで Want-Content-Digest を使用する

次のメッセージは、受信者に SHA-512 アルゴリズムを使用して `Content-Digest` ヘッダーを送信するよう要求します。

```http
Want-Content-Digest: sha-512=10
```

### 複数の値を持つ Want-Content-Digest

次のヘッダーは 3 つのアルゴリズムを含み、受信者が使用すべき優先ダイジェストアルゴリズムが SHA-256 で、次に SHA-512、MD5 であることを示します。

```http
Want-Content-Digest: md5=1, sha-512=2, sha-256=3
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

このヘッダーには仕様で定義されたブラウザー統合がないため、「ブラウザーの互換性」は適用されません。
開発者は、アプリケーション固有の実装動作を提供するために、`fetch()` を使用して HTTP ヘッダーを設定および取得できます。

## 関連情報

- {{HTTPHeader("Content-Digest")}}, {{HTTPHeader("Repr-Digest")}}, {{HTTPHeader("Want-Repr-Digest")}} ダイジェストヘッダー
- [Digital Signatures for APIs](https://developer.ebay.com/develop/guides/sell/digital-signatures-for-apis) SDK ガイドでは、HTTP 呼び出しにおけるデジタル署名に `Content-Digest` を使用しています（developer.ebay.com）

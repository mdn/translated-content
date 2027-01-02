---
title: Use-As-Dictionary ヘッダー
short-title: Use-As-Dictionary
slug: Web/HTTP/Reference/Headers/Use-As-Dictionary
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

HTTP の **`Use-As-Dictionary`** レスポンスヘッダーは、この{{glossary("Compression Dictionary Transport", "圧縮辞書転送")}}辞書を将来のリクエストに使用できるマッチ基準を列挙します。

ブラウザーは、このヘッダーを伴うレスポンスが[鮮度](/ja/docs/Web/HTTP/Guides/Caching#鮮度と有効期限)を保っている間、または `stale-while-revalidate` によりレスポンスが古いまま提供される間だけ、その辞書を使用します。`no-cache` または `no-store` を伴って送信されたレスポンスは辞書として使用されず、`must-revalidate` を伴って送信されたレスポンスは `max-age` が期限切れになるまで使用されます。詳しくは[辞書の鮮度](/ja/docs/Web/HTTP/Guides/Compression_dictionary_transport#辞書の鮮度)を参照してください。

詳しくは、[圧縮辞書転送ガイド](/ja/docs/Web/HTTP/Guides/Compression_dictionary_transport)を参照してください。

## 構文

```http
Use-As-Dictionary: match="<url-pattern>"
Use-As-Dictionary: match-dest=("<destination1>" "<destination2>", …)
Use-As-Dictionary: id="<string-identifier>"
Use-As-Dictionary: type="raw"

// 複数指定、順序は任意
Use-As-Dictionary: match="<url-pattern>", match-dest=("<destination1>")
```

## ディレクティブ

- `match`
  - : [URL Pattern](/ja/docs/Web/API/URL_Pattern_API)を含む文字列値です。URL がこのパターンに一致するリソースだけが、このリソースを辞書として使用できます。正規表現のキャプチャグループは使用できないため、{{domxref("URLPattern.hasRegExpGroups")}} は `false` でなければなりません。
- `match-dest`
  - : スペース区切りの文字列リストで、各文字列は引用符で囲み、リスト全体は括弧で囲みます。この辞書を使用できるリクエストが一致しなければならない、[Fetch リクエストの宛先](/ja/docs/Web/API/Request/destination)のリストを指定します。
- `id`
  - : 辞書のサーバー識別子を指定する文字列値です。ブラウザーがこの辞書を使用できるリソースをリクエストするとき、{{HTTPHeader("Dictionary-ID")}} リクエストヘッダーにこの ID 値が追加されます。
- `type`
  - : 提供される辞書のファイル形式を記述する文字列値です。現在は `raw`（デフォルト）だけがサポートされているため、将来の互換性のための指定です。

## 例

### パスの接頭辞

```http
Use-As-Dictionary: match="/product/*"
```

この辞書は、URL が `/product/` で始まる場合だけ使用されます。

### バージョン付きディレクトリー

```http
Use-As-Dictionary: match="/app/*/main.js"
```

ワイルドカードを使用して、ファイルの複数のバージョンに一致させます。

### デスティネーション

```http
Use-As-Dictionary: match="/product/*", match-dest=("document")
```

`match-dest` を使用して、辞書を `document` リクエストだけに使用します。例えば、`<script src="/product/js/app.js">` のリソースリクエストは一致しません。

```http
Use-As-Dictionary: match="/product/*", match-dest=("document" "frame")
```

この辞書は、最上位の文書と iframe の両方に一致させることができます。

### ID

```http
Use-As-Dictionary: match="/product/*", id="dictionary-12345"
```

この例のように `Use-As-Dictionary` に `id` ディレクティブが含まれる場合、この辞書を使用できるリソースに対するリクエストヘッダーには、{{HTTPHeader("Dictionary-ID")}} に `id` 値が含まれます。リソースリクエストには、{{HTTPHeader("Available-Dictionary")}} ヘッダーに、コロンで囲んだ辞書の SHA-256 ハッシュも含まれます。

```http
Accept-Encoding: gzip, br, zstd, dcb, dcz
Available-Dictionary: :pZGm1Av0IEBKARczz7exkNYsZb8LzaMrV7J32a2fFG4=:
Dictionary-ID: "dictionary-12345"
```

サーバーは、`Available-Dictionary` ヘッダーのハッシュを確認しなければなりません。`Dictionary-ID` はサーバーが辞書を識別するための追加情報ですが、`Available-Dictionary` ヘッダーの代わりにはなりません。

### type

```http
Use-As-Dictionary: match="/product/*", type="raw"
```

現在は `raw`（デフォルト）のみサポートされているため、将来の互換性のための指定です。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [圧縮辞書転送ガイド](/ja/docs/Web/HTTP/Guides/Compression_dictionary_transport)
- {{HTTPHeader("Available-Dictionary")}}
- {{HTTPHeader("Dictionary-ID")}}

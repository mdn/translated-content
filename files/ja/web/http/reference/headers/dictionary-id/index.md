---
title: Dictionary-ID ヘッダー
short-title: Dictionary-ID
slug: Web/HTTP/Reference/Headers/Dictionary-ID
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

HTTP の **`Dictionary-ID`** リクエストヘッダーは、サーバーのレスポンスを圧縮する際に使用できる辞書を参照します。これは{{glossary("Compression Dictionary Transport", "圧縮辞書転送")}}で使用します。

サーバーは、レスポンスに {{httpheader("Use-As-Dictionary")}} ヘッダーを送信することで、リソースを辞書として使用できることを示せます。サーバーは `Use-As-Dictionary` ヘッダーに `id` ディレクティブを含めることで、辞書に ID 値を割り当てることもできます。サーバーがこれを行う場合、ブラウザーが辞書で圧縮できるリソースをリクエストするとき、リソースリクエストに `Dictionary-ID` ヘッダーを含め、その値を `Use-As-Dictionary` に指定された ID と一致させる必要があります。

これにより、サーバーは任意のキーで参照される辞書を識別して検索できます。辞書を{{glossary("Hash_function", "ハッシュ")}}をキーとして使用する必要がなくなります（この方法を使用する場合、サーバーはリソースが最終的に辞書として使用される可能性を考慮し、`Use-As-Dictionary` ヘッダーを含むすべてのレスポンスをハッシュしなければなりません）。

サーバーは `Dictionary-ID` から辞書を識別して検索できますが、正しい一致であることを確認するために、`Available-Dictionary` ヘッダーのハッシュも確認しなければならないことに注意してください。

詳しくは、[圧縮辞書転送ガイド](/ja/docs/Web/HTTP/Guides/Compression_dictionary_transport)を参照してください。

## 構文

```http
Dictionary-ID: "<string-identifier>"
```

## ディレクティブ

- `<string-identifier>`
  - : サーバーが割り当てた辞書の ID を表す文字列です。

## 例

例えば、サーバーが `id="dictionary-12345"` ディレクティブを含む `Use-As-Dictionary` ヘッダーを送信したとします。

```http
Use-As-Dictionary: match="/js/app.*.js", id="dictionary-12345"
```

クライアントが一致するリソースをリクエストすると、この `id` 値を `Dictionary-ID` ヘッダーに含めます。

```http
Accept-Encoding: gzip, br, zstd, dcb, dcz
Available-Dictionary: :pZGm1Av0IEBKARczz7exkNYsZb8LzaMrV7J32a2fFG4=:
Dictionary-ID: "dictionary-12345"
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [圧縮辞書転送ガイド](/ja/docs/Web/HTTP/Guides/Compression_dictionary_transport)
- {{HTTPHeader("Available-Dictionary")}}
- {{HTTPHeader("Use-As-Dictionary")}}

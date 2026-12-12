---
title: Available-Dictionary ヘッダー
short-title: Available-Dictionary
slug: Web/HTTP/Reference/Headers/Available-Dictionary
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

HTTP の **`Available-Dictionary`** リクエストヘッダーは、ブラウザーがサーバーに対して、リソースリクエストに最も一致する辞書を指定し、サーバーが{{glossary("Compression Dictionary Transport", "圧縮辞書転送")}}を使用できるようにします。

クライアントは、`dcb` または `dcz` エンコーディングに対応している場合、`Available-Dictionary` ヘッダーを送信できます。このヘッダーには、辞書の内容から算出した SHA-256 {{glossary("Hash_function", "ハッシュ")}}を、コロンで囲んだ Base64 エンコード形式で指定します。

詳しくは、[圧縮辞書転送ガイド](/ja/docs/Web/HTTP/Guides/Compression_dictionary_transport)を参照してください。

## 構文

```http
Available-Dictionary: :<base64-hash>:
```

## ディレクティブ

- `<base64-hash>`
  - : 辞書の内容の SHA-256 {{glossary("Hash_function", "ハッシュ")}}を Base64 エンコードしたものです。

## 例

```http
Accept-Encoding: gzip, br, zstd, dcb, dcz
Available-Dictionary: :pZGm1Av0IEBKARczz7exkNYsZb8LzaMrV7J32a2fFG4=:
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [圧縮辞書転送ガイド](/ja/docs/Web/HTTP/Guides/Compression_dictionary_transport)
- {{HTTPHeader("Use-As-Dictionary")}}
- {{HTTPHeader("Dictionary-ID")}}

---
title: Compression Dictionary Transport (圧縮辞書転送)
slug: Glossary/Compression_dictionary_transport
l10n:
  sourceCommit: be35405059b9fb289689a9c168e0833fb76faa29
---

**Compression Dictionary Transport**（圧縮辞書転送）は、{{glossary("Brotli compression", "Brotli 圧縮")}}や {{glossary("Zstandard compression", "Zstandard 圧縮")}}の標準の静的辞書ではなく、共有の圧縮辞書を使うことで、HTTP レスポンスの転送サイズを劇的に削減する方法です。

たとえば、`app.v2.js` をダウンロードするとき、クライアントが既に `app.v1.js` を持っていれば、それを辞書として使ってそのテキストを参照でき、実質的に差分と `v1` ファイルへの少量の参照だけをダウンロードできます。

詳しくは[圧縮辞書転送ガイド](/ja/docs/Web/HTTP/Guides/Compression_dictionary_transport)を参照してください。

## 関連情報

- [圧縮辞書転送ガイド](/ja/docs/Web/HTTP/Guides/Compression_dictionary_transport)
- 関連する用語集の用語:
  - {{Glossary("Brotli compression", "Brotli 圧縮")}}
  - {{Glossary("Zstandard compression", "Zstandard 圧縮")}}
- [`<link rel="compression-dictionary">`](/ja/docs/Web/HTML/Reference/Attributes/rel/compression-dictionary)
- {{HTTPHeader("Accept-encoding")}}
- {{HTTPHeader("Content-encoding")}}
- {{HTTPHeader("Available-Dictionary")}}
- {{HTTPHeader("Dictionary-ID")}}
- {{HTTPHeader("Use-As-Dictionary")}}
- [RFC 9842: Compression Dictionary Transport](https://httpwg.org/specs/rfc9842.html) <sup>(英語)</sup>

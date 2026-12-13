---
title: Compression Dictionary Transport （圧縮辞書転送）
slug: Glossary/Compression_dictionary_transport
l10n:
  sourceCommit: 2547f622337d6cbf8c3794776b17ed377d6aad57
---

**Compression Dictionary Transport**（圧縮辞書転送）は、{{glossary("Brotli compression")}} や {{glossary("Zstandard compression")}} の標準の静的辞書ではなく、共有の圧縮辞書を使うことで、HTTP レスポンスの転送サイズを劇的に削減する方法です。

たとえば、`app.v2.js` をダウンロードするとき、クライアントが既に `app.v1.js` を持っていれば、それを辞書として使ってそのテキストを参照でき、実質的に差分と `v1` ファイルへの少量の参照だけをダウンロードできます。

詳しくは [Compression Dictionary Transport ガイド](/ja/docs/Web/HTTP/Guides/Compression_dictionary_transport) を参照してください。

## 関連情報

- [Compression Dictionary Transport ガイド](/ja/docs/Web/HTTP/Guides/Compression_dictionary_transport)
- 関連する用語集の用語:
  - {{Glossary("Brotli compression")}}
  - {{Glossary("Zstandard compression")}}
- [`<link rel="compression-dictionary">`](/ja/docs/Web/HTML/Reference/Attributes/rel/compression-dictionary)
- {{HTTPHeader("Accept-encoding")}}
- {{HTTPHeader("Content-encoding")}}
- {{HTTPHeader("Available-Dictionary")}}
- {{HTTPHeader("Dictionary-ID")}}
- {{HTTPHeader("Use-As-Dictionary")}}
- [仕様書ドラフト](https://datatracker.ietf.org/doc/draft-ietf-httpbis-compression-dictionary/)

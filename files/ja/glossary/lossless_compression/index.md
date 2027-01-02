---
title: Lossless compression (可逆圧縮)
slug: Glossary/Lossless_compression
l10n:
  sourceCommit: 2547f622337d6cbf8c3794776b17ed377d6aad57
---

**可逆圧縮** (Lossless compression) は、圧縮データから元のデータを完全に再構築できるデータ圧縮アルゴリズムの分類です。可逆圧縮方式は可逆的です。可逆圧縮の例としては、{{glossary("GZip_compression", "gzip")}}、{{glossary("Brotli_compression", "Brotli")}}、{{glossary("Zstandard compression", "Zstandard")}}、{{glossary("WebP")}}、{{glossary("PNG")}} があります。

一方、{{glossary("Lossy compression", "非可逆圧縮")}}は元のファイルから一部のデータを破棄して不正確な近似値を使用するため、不可逆な圧縮方法です。
圧縮レベルやエンコード時に使用するオプションによっては、{{glossary("WebP")}}などの圧縮方式は[可逆圧縮と非可逆圧縮の両方](https://developers.google.com/speed/webp/docs/compression)に対応しています。

## 関連情報

- 関連用語:
  - {{glossary("Lossy compression", "非可逆圧縮")}}

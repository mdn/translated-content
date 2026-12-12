---
title: "PerformanceResourceTiming: contentEncoding プロパティ"
short-title: contentEncoding
slug: Web/API/PerformanceResourceTiming/contentEncoding
l10n:
  sourceCommit: be35405059b9fb289689a9c168e0833fb76faa29
---

{{APIRef("Performance API")}}{{AvailableInWorkers}}{{SeeCompatTable}}

**`contentEncoding`** は {{domxref("PerformanceResourceTiming")}} インターフェイスの読み取り専用プロパティで、取得したリソースのコンテンツエンコーディングを示す文字列です。

コンテンツエンコーディングは、リソースのフェッチレスポンスで送信される {{httpheader("Content-Encoding")}} HTTP ヘッダーから取得します。

## 値

コンテンツのエンコーディングを示す文字列です。
許容される値は次のとおりです。

- `gzip`
  - : [Lempel-Ziv coding](https://ja.wikipedia.org/wiki/LZ77) (LZ77) と 32 ビット CRC を使用した形式です。
    UNIX の _gzip_ プログラムで使用される元の形式です。
    HTTP/1.1 標準では、互換性のため、このコンテンツエンコーディングに対応するサーバーは、`x-gzip` を別名として認識することも推奨しています。
- `compress`
  - : [Lempel-Ziv-Welch](https://ja.wikipedia.org/wiki/LZW) (LZW) アルゴリズムを使用した形式です。
    値名は、このアルゴリズムを実装した UNIX の _compress_ プログラムに由来します。
    _compress_ プログラムが多くの UNIX ディストリビューションからなくなったのと同様に、このコンテンツエンコーディングは、特許の問題（一部は 2003 年に期限切れ）を理由として、現在では多くのブラウザーで使用されていません。
- `deflate`
  - : [zlib](https://ja.wikipedia.org/wiki/Zlib) 構造（{{rfc(1950)}} で定義）と [_deflate_](/ja/docs/Glossary/deflate) 圧縮アルゴリズム（{{rfc(1951)}} で定義）を使用した形式です。
- `br`
  - : {{glossary("Brotli compression", "Brotli")}} アルゴリズム構造を使用した形式です（{{rfc(7932)}} で定義）。
- `zstd`
  - : {{glossary("Zstandard compression", "Zstandard")}} アルゴリズム構造を使用した形式です（{{rfc(8878)}} で定義）。
- `dcb` {{experimental_inline}}
  - : [Dictionary-Compressed Brotli アルゴリズム](https://httpwg.org/specs/rfc9842.html#dictionary-compressed-brotli)を使用した形式です。[圧縮辞書転送](/ja/docs/Web/HTTP/Guides/Compression_dictionary_transport)を参照してください。
- `dcz` {{experimental_inline}}
  - : [Dictionary-Compressed Zstandard アルゴリズム](https://httpwg.org/specs/rfc9842.html#dictionary-compressed-zstandard)を使用した形式です。[圧縮辞書転送](/ja/docs/Web/HTTP/Guides/Compression_dictionary_transport)を参照してください。

## 例

### リソースのフィルタリング

`contentEncoding` プロパティは、特定のリソースタイミング項目だけを取得するために使用できます。例えば、[圧縮辞書転送](/ja/docs/Web/HTTP/Guides/Compression_dictionary_transport)に関連する項目だけを取得できます。

次の例は {{domxref("PerformanceObserver")}} を使用して、ブラウザーのパフォーマンスタイムラインに記録された新しい `resource` パフォーマンス項目を通知します。
オブザーバーを生成する前に記録された項目にもアクセスできるよう、`buffered` オプションを使用します。

```js
const observer = new PerformanceObserver((list) => {
  const dictionaryCompressedResources = list
    .getEntries()
    .filter(
      (entry) =>
        entry.contentEncoding === "dcb" || entry.contentEncoding === "dcz",
    );
  console.log(dictionaryCompressedResources);
});

observer.observe({ type: "resource", buffered: true });
```

次の例は {{domxref("Performance.getEntriesByType()")}} を使用します。このメソッドを呼び出した時点でブラウザーのパフォーマンスタイムラインに存在する `resource` パフォーマンス項目だけが表示されます。

```js
const dictionaryCompressedResources = performance
  .getEntriesByType("resource")
  .filter(
    (entry) =>
      entry.contentEncoding === "dcb" || entry.contentEncoding === "dcz",
  );
console.log(dictionaryCompressedResources);
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

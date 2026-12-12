---
title: 圧縮辞書転送
slug: Web/HTTP/Guides/Compression_dictionary_transport
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

**圧縮辞書転送**は、共有の圧縮辞書を使用して HTTP レスポンスの転送サイズを大幅に縮小する方法です。

## 概要

圧縮アルゴリズムは、ネットワーク経由でダウンロードされるリソースのサイズを縮小し、帯域幅のコストとページの読み込みにかかる時間を短縮するために、HTTP で使用されています。可逆圧縮 HTTP 圧縮アルゴリズムは、ソース内の冗長性、例えば文字列 `"function"` のようなテキストが繰り返されている場所を見つけることで機能します。そして、冗長な文字列のコピーを 1 つだけ記載し、リソース内のその文字列の出現箇所をそのコピーへの参照に置き換えます。参照は文字列よりも短いので、圧縮されたバージョンは短くなります。

> [!NOTE]
> この技術に対する以前の試みは SDCH (Shared Dictionary Compression for HTTP) と呼ばれていましたが、広く対応されることはなく、2017 年に除去されました。圧縮辞書転送は、より広く業界で合意された、よりよく定義され、より堅牢な実装です。

例えば、この JavaScript を考えてみましょう。

```js
function a() {
  console.log("Hello World!");
}

function b() {
  console.log("I am here");
}
```

これは、繰り返し出現する文字列を、以前出現した位置と文字数への参照に置き換えることで圧縮できます。

```plain
function a() {
  console.log("Hello World!");
}

[0:9]b[10:20]I am here[42:46]
```

この例では、`[0:9]` は、文字 0 から始まる 9 文字をコピーすることを示しています。これは概念を説明するための簡略化した例であり、実際のアルゴリズムはこれより複雑です。

クライアントは、ダウンロード後に圧縮を解除して、元の圧縮されていないリソースを復元することができます。

### 圧縮辞書

{{glossary("Brotli compression")}} や {{glossary("Zstandard compression")}} などのアルゴリズムは、よく使用される文字列の辞書を使用することでさらに効率を高めているため、圧縮リソースにそれらのコピーを用意する必要はありません。これらのアルゴリズムには、 HTTP レスポンスの圧縮に使用される、あらかじめ定義された既定の辞書が付属しています。

圧縮辞書転送は、これに基づいて、特定のリソースセットに特に適用できる辞書を自身で提供できるようにします。これにより、圧縮アルゴリズムは、リソースの圧縮および解凍時に、その辞書をバイトのソースとして参照することができます。

前回の例からの参照が共通辞書に含まれていると想定すると、これはさらに次のように縮小することができます。

```plain
[d0:9]a[d10:20]Hello World![d42:46]
[d0:9]b[d10:20]I am here[d42:46]
```

辞書は、圧縮辞書転送にのみ必要な別個のリソースでも、ウェブサイトがとにかく必要とするリソースでもかまいません。

例えば、ウェブサイトで JavaScript ライブラリーを使用しているとします。通常、ライブラリーの特定のバージョンを読み込み、`<script src="my-library.v1.js">` のように、ライブラリーの名前の中にバージョン名を含めるでしょう。ブラウザーがページを読み込むと、ライブラリーのコピーがサブリソースとして読み取られます。

ライブラリーを v2 に更新しても、ライブラリーのコードのほとんどは同じままです。ブラウザーに `my-library.v2.js` の圧縮辞書として `my-library.v1.js` を使用するよう指示することで、`my-library.v2.js` のダウンロードサイズを大幅に縮小できます。v1 と v2で共通するすべての文字列は、ブラウザーがすでに持っているため、v2 のダウンロードに含める必要がありません。`my-library.v2.js` のダウンロードサイズのほとんどは、2 つのバージョンの差分だけになります。

圧縮辞書転送は、既定の組み込み辞書を使用した圧縮よりも、桁違いの圧縮率を実現できます。実際の結果については、[圧縮辞書転送の例](https://github.com/WICG/compression-dictionary-transport/blob/main/examples.md) をご覧ください。

## 辞書の書式

圧縮辞書は、特定の書式に従ったり、特定の {{Glossary("MIME type", "MIME タイプ")}}を保有したりしません。これは通常のファイルです。

通常、ファイルの以前のバージョンには類似のコンテンツが多く含まれているため、優れた辞書として活用できます。
ファイルの以前のバージョンを辞書として使用することで、圧縮アルゴリズムは変更されていないコンテンツをすべて効率的に参照し、新しいバージョンにおける相対的に小さな違いを捕捉できます。この手法は、デルタ圧縮と呼ばれています。

別の手法としては、よく使用される文字列（例えば HTML テンプレート）を新しい `dictionary.txt` ファイルにまとめて、ウェブサイト上の HTML ページを圧縮するために使用できるようにします。これをさらに最適化するには、例えば [Brotli の辞書ジェネレーター](https://github.com/google/brotli/blob/master/research/dictionary_generator.cc)などの専用ツールを使用します。このツールは、辞書のサイズを最小に縮小し、重複を最小限に抑えます。

辞書は、バイナリー形式を効果的に圧縮することもできます。例えば、[WASM](/ja/docs/WebAssembly) バイナリーファイルは、デルタ圧縮の恩恵を受けることができる大きなリソースです。

## 既存のリソースを辞書として使用

リソースを辞書として使用するには、サーバーは、リソースを提供するレスポンスに {{HTTPHeader("Use-As-Dictionary")}} ヘッダーを含める必要があります。

```http
Use-As-Dictionary: match="/js/app.*.js"
```

このヘッダーの値は、このリソースを辞書として使用できるリソースを示します。この場合、指定された[パターン](/ja/docs/Web/API/URL_Pattern_API)と URL が一致するすべてのリソースが含まれます。

後で、指定されたパターン（例えば、`app.v2.js`）と一致するリソースがリクエストされた場合、リクエストには、利用可能な辞書の SHA-256 ハッシュが {{HTTPHeader("Available-Dictionary")}} ヘッダーに、 `dcb` や `dcz` の値が {{HTTPHeader("Accept-Encoding")}} ヘッダーに含まれます。（Brotli または ZStandard を適宜使用してデルタ圧縮を行う場合）。

```http
Accept-Encoding: gzip, br, zstd, dcb, dcz
Available-Dictionary: :pZGm1Av0IEBKARczz7exkNYsZb8LzaMrV7J32a2fFG4=:
```

サーバーは、 {{HTTPHeader("Content-Encoding")}} ヘッダーで指定されたコンテンツエンコード方式で、適切にエンコードされたレスポンスを返します。

```http
Content-Encoding: dcb
```

レスポンスがキャッシュ可能である場合、キャッシュが辞書圧縮されたリソースを、それをサポートしていないクライアントに配信したり、間違った辞書で圧縮されたレスポンスを配信したりすることを防ぐため、 {{HTTPHeader("Vary")}} ヘッダーを含める必要があります。

```http
Vary: accept-encoding, available-dictionary
```

オプションの `id` を {{HTTPHeader("Use-As-Dictionary")}} ヘッダーで指定することもできます。これにより、サーバーはハッシュで辞書ファイルを格納していない場合でも、辞書ファイルを簡単に見つけることができます。

```http
Use-As-Dictionary: match="/js/app.*.js", id="dictionary-12345"
```

これが指定された場合、その値は、今後のリクエストで {{HTTPHeader("Dictionary-ID")}} ヘッダーで送信されます。

```http
Accept-Encoding: gzip, br, zstd, dcb, dcz
Available-Dictionary: :pZGm1Av0IEBKARczz7exkNYsZb8LzaMrV7J32a2fFG4=:
Dictionary-ID: "dictionary-12345"
```

サーバーは、 `Available-Dictionary` ヘッダーのハッシュを調べる必要があります。`Dictionary-ID` は、サーバーが辞書を識別するための追加情報であり、`Available-Dictionary` ヘッダーの代わりになるものではありません。

## 独立した辞書

HTML 文書は、ブラウザーに圧縮辞書を提供できます。この辞書は、ブラウザーが {{htmlelement("script")}} タグなどの要素を介してすでにダウンロードしているリソースであってはいけません。これを行うには 2 つの方法があります。

- {{HTMLElement("link")}} 要素に [`rel`](/ja/docs/Web/HTML/Reference/Attributes/rel) 属性を `compression-dictionary` にしたものを記述してください。

  ```html
  <link rel="compression-dictionary" href="/dictionary.dat" />
  ```

- {{HTTPHeader("Link")}} ヘッダーを使用して辞書を参照します。

  ```http
  Link: </dictionary.dat>; rel="compression-dictionary"
  ```

ブラウザーはアイドル時間中にこの辞書をダウンロードし、そのレスポンスには {{HTTPHeader("Use-As-Dictionary")}} ヘッダーが記載されていなければなりません。

```http
Use-As-Dictionary: match="/js/app.*.js"
```

ここからは、一致するリソースがリクエストされた場合、前回の例と同様のプロセスになります。

## 辞書の鮮度

{{HTTPHeader("Use-As-Dictionary")}} ヘッダーを伴うレスポンスは、{{HTTPHeader("Cache-Control")}} ヘッダーを介して、ブラウザーが辞書を保存するかどうかと保存期間を決定します。ブラウザーは、そのレスポンスが[鮮度](/ja/docs/Web/HTTP/Guides/Caching#鮮度と有効期限)を保っている間、または [`stale-while-revalidate`](/ja/docs/Web/HTTP/Reference/Headers/Cache-Control#stale-while-revalidate) ディレクティブにより、古いレスポンスを提供できる間だけ、保存済みの辞書を使用します。具体的には、次のようになります。

- [`no-store`](/ja/docs/Web/HTTP/Reference/Headers/Cache-Control#no-store) を指定すると、ブラウザーはレスポンスを一切保存しません。[`no-cache`](/ja/docs/Web/HTTP/Reference/Headers/Cache-Control#no-cache) を指定すると保存はできますが、再利用する前に再検証が必要です。いずれの場合も、他のディレクティブに関係なく、ブラウザーはレスポンスを辞書として使用しません。
- `max-age=0` と `stale-while-revalidate=<seconds>` を組み合わせると、ブラウザーは辞書を保存できます。辞書の保存期間は `stale-while-revalidate` ウィンドウの長さになります。
- [`must-revalidate`](/ja/docs/Web/HTTP/Reference/Headers/Cache-Control#must-revalidate) を指定すると、`stale-while-revalidate` ウィンドウは無効になり、辞書は `max-age` の期間だけ存続します。`max-age=0` の場合、ブラウザーは保存しません。
- [`s-maxage`](/ja/docs/Web/HTTP/Reference/Headers/Cache-Control#s-maxage) ディレクティブは、ブラウザーがプライベートキャッシュであるため適用されません。

HTML 文書は、サーバーがしばしば `no-cache` または `max-age=0, must-revalidate` を送ってブラウザーに常に再検証させるため、他のリソースよりも影響を受けます。そのような文書は、`match` パターンの書き方に関係なく、次のバージョンに対する辞書として自身を提供できません。

この場合、ブラウザーは辞書を暗黙に破棄します。`Use-As-Dictionary` ヘッダーをエラーなく受け入れますが、後でパターンに一致するリクエストには {{HTTPHeader("Available-Dictionary")}} ヘッダーが付きません。開発者ツールでこの問題を確認できます。例えば Chrome では、[問題パネル](https://developer.chrome.com/docs/devtools/issues)<sup>(英語)</sup>に理由が表示されます。問題には「The response can't be used as a dictionary because its freshness is expired」と、辞書を提供したレスポンス名が示されます。

## 辞書圧縮レスポンスの作成

辞書圧縮されたレスポンスは、 Brotli または ZStandard アルゴリズムのいずれかを使用することができますが、 2 つの追加要件があります。マジックヘッダーと埋め込み辞書ハッシュも記載する必要があります。

辞書圧縮されたリソースは動的に作成できますが、静的リソースの場合は、ビルド時に事前に作成しておくほうがよいでしょう。以前のバージョンを辞書として使用する場合は、作成するデルタ圧縮バージョンの数を決定する必要があります。最後のバージョンのみ、あるいは X の値に応じた最後の X バージョン分です。

名前付き辞書ファイル `dictionary.text` と、圧縮するファイル `data.text` が指定されている場合、次の Bash コマンドは Brotli を使用してファイルを圧縮し、`data.txt.dcb` という名前の圧縮ファイルを作成します。

```bash
echo -en '\xffDCB' > data.txt.dcb && \
openssl dgst -sha256 -binary dictionary.txt >> data.txt.dcb && \
brotli --stdout -D dictionary.txt data.txt >> data.txt.dcb
```

同じ入力ファイルが指定されている場合、次の Bash コマンドは ZStandard を使用してファイルを圧縮し、名前付き圧縮ファイル `data.txt.dcz` を作成します。

```bash
echo -en '\x5e\x2a\x4d\x18\x20\x00\x00\x00' > data.txt.dcz && \
openssl dgst -sha256 -binary dictionary.txt >> data.txt.dcz && \
zstd -D dictionary.txt -f -o tmp.zstd data.txt && \
cat tmp.zstd >> data.txt.dcz
```

このためには、{{glossary("OpenSSL")}} に加えて Brotli または ZStandard をローカルにインストールする必要があります。

## 制限

圧縮アルゴリズムはセキュリティ攻撃の危険性があるため、圧縮辞書転送には、次のような制限がいくつかあります。

- 辞書は、辞書を使用するリソースと同じオリジンである必要があります。
- 辞書圧縮されたリソースは、文書のオリジンと同じオリジンであるか、 [CORS](/ja/docs/Web/HTTP/Guides/CORS) ルールに従う必要があり、したがって [`crossorigin`](/ja/docs/Web/HTML/Reference/Attributes/crossorigin) 属性でリクエストされ、適切な {{HTTPHeader("Access-Control-Allow-Origin")}} ヘッダーで提供されなければなりません。
- 辞書は通常の HTTP キャッシュの分割によってバインドされるため、同じリソースをダウンロードしても、その辞書はオリジン間で共有することはできません。辞書は、それぞれのオリジンについて再度ダウンロードする必要があります。

さらに、辞書自体が追跡の手がかりとなる可能性があるため、クッキーが無効になっている場合や、追加のプライバシー保護機能が有効になっている場合、ブラウザーがこの機能を制限する場合があります。

ほかのリソースと同様に、ウェブサイトが {{HTTPHeader("Content-Security-Policy")}} ヘッダーを使用している場合、読み込むためには圧縮辞書を許可されたソースに含める必要があります。
特に、[独立した辞書](#独立した辞書)を [`<link rel="compression-dictionary">`](/ja/docs/Web/HTML/Reference/Attributes/rel/compression-dictionary)で読み込む場合、辞書の場所を `connect-src` ディレクティブ（`connect-src` が設定されていない場合は `default-src`）で許可しなければなりません。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- 用語集:
  - {{Glossary("Brotli compression", "Brotli 圧縮")}}
  - {{Glossary("Zstandard compression", "Zstandard 圧縮")}}
- [`<link rel="compression-dictionary">`](/ja/docs/Web/HTML/Reference/Attributes/rel/compression-dictionary)
- {{HTTPHeader("Accept-encoding")}}
- {{HTTPHeader("Content-encoding")}}
- {{HTTPHeader("Available-Dictionary")}}
- {{HTTPHeader("Dictionary-ID")}}
- {{HTTPHeader("Use-As-Dictionary")}}
- [RFC 9842: Compression Dictionary Transport](https://www.rfc-editor.org/info/rfc9842/) <sup>(英語)</sup>
- [Resources for Compression Dictionary Transport](https://use-as-dictionary.com/) <sup>(英語)</sup>

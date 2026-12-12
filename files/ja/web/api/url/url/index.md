---
title: "URL: URL() コンストラクター"
short-title: URL()
slug: Web/API/URL/URL
l10n:
  sourceCommit: ff6ea228e06e7dcb616b848ae04f0469d67529f7
---

{{APIRef("URL API")}} {{AvailableInWorkers}}

**`URL()`** コンストラクターは、引数によって定義された URL を表す、新しく生成された {{domxref("URL")}} オブジェクトを返します。

与えられたベース URL または結果の URL が有効な絶対 URL でない場合、JavaScript の {{jsxref("TypeError")}} 例外が発生します。

## 構文

```js-nolint
new URL(url)
new URL(url, base)
```

### 引数

- `url`
  - : 文字列または{{Glossary("stringifier", "文字列化")}}のあるその他のオブジェクトで、絶対またはベース URL に対する相対参照を表します。
    `url` が相対参照である場合、`base` は必須であり、最終的な URL を解決するために使用されます。
    `url` が絶対 URL である場合、指定された `base` は結果の URL を作成するためには使用されません。
- `base` {{optional_inline}}
  - : 文字列で、`url` が相対参照の場合に使用するベース URL を表します。指定された場合、これは絶対 URL でなければなりません。

    `base` を指定した場合、解決した URL は単に `url` と `base` を結合したものではありません。
    親ディレクトリーおよびカレントディレクトリーへの相対参照は、`base` URL の最後のスラッシュまでのパス部分をカレントディレクトリーとした相対で解決されます。ただし、最後のスラッシュ以降は含まれません。
    ルートへの相対参照は、ベースを原点とした相対で解決されます。
    詳細については、[URL への相対参照の解決](/ja/docs/Web/API/URL_API/Resolving_relative_references)を参照してください。

> [!NOTE]
> 引数 `url` と `base` はそれぞれ、渡された値を何でも、{{domxref("HTMLAnchorElement")}} や {{domxref("HTMLAreaElement")}} であっても文字列化します。これは、文字列を受け入れる他の Web API と同様です。
> 具体的な例としては、既存の {{domxref("URL")}} オブジェクトをどちらの引数にも使用することができ、そのオブジェクトの {{domxref("URL.href", "href")}} プロパティに文字列化されます。

### 例外

- {{jsxref("TypeError")}}
  - : `url`（絶対 URL の場合）または `base` + `url`（相対 URL の場合）が、有効な URL ではない場合。

## 例

> [!NOTE]
> [相対参照の URL への解決](/ja/docs/Web/API/URL_API/Resolving_relative_references)では、さまざまな `url` と `base` 値が最終的な絶対 URL に解決される方法を説明するさらなる例が提供されています。

### ベース URL なしでの使用

```js
new URL("https://example.org");
// => 'https://example.org/'
```

### ベース URL ありでの使用

`url` が絶対 URL の場合、結果を生成する際に `base` は使用されません。

```js
new URL("https://example.org", "https://example.com");
// => 'https://example.org/'

new URL("https://example.org", "https://example.com/base1/base2");
// => 'https://example.org/'
```

`url` が `//` で始まる場合、`base` の[スキーム](/ja/docs/Web/URI/Reference/Schemes)を使用して解決します。

```js
new URL("//example.org", "wss://example.com");
// => 'wss://example.org/'
```

`url` が `/` で始まる場合、`base` のルートディレクトリーから解決します。

```js
new URL("/", "https://example.com");
// => 'https://example.com/'

new URL("/url1/url2", "https://example.com/");
// => 'https://example.com/url1/url2'

new URL("/url1/url2", "https://example.com/base1/base2");
// => 'https://example.com/url1/url2'
```

その他の場合、`url` は `base` の末尾のディレクトリーから解決します。

```js
new URL("url1/url2", "https://example.com/base1/base2");
// => 'https://example.com/base1/url1/url2'

new URL("url1/url2", "https://example.com/base1/base2/");
// => 'https://example.com/base1/base2/url1/url2'
```

### URL 引数

`url` に引数が含まれる場合、それらは結果に保持されます。

```js
new URL("/url1?query1", "https://example.com/base1");
// => 'https://example.com/url1?query1'
```

`url` が空文字列でない場合、`base` の引数はすべて除去されます。

```js
new URL("/url1", "https://example.com/base1?query=1");
// => 'https://example.com/url1'

new URL("", "https://example.com/base1?query=1");
// => 'https://example.com/base1?query=1'
```

### `URL` オブジェクトでの使用

`URL` オブジェクトは文字列化できるため、コンストラクターに渡すこともできます。

```js
const example = new URL("https://example.com/");

new URL(example);
// => "https://example.com/"

new URL("/url1/url2", example);
// => 'https://example.com/url1/url2'
```

### エラーの場合

`url` が相対 URL の場合、`base` を指定しなければなりません。

```js
new URL("/url1/url2");
// TypeError 例外: '/url1/url2' を解決できません
```

`base` を指定する場合、`url` が絶対 URL の場合でも絶対 URL でなければなりません。

```js
new URL("https://example.org/url1/url2", "/base1/base2");
// TypeError 例外: `base` が絶対 URLではありません
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("URL.parse_static", "URL.parse()")}}: 例外を発生しないこのコンストラクターの代用
- [`URL` のポリフィル (`core-js`)](https://core-js.io/docs/features/web-standards/url)
- 所属しているインターフェイス: {{domxref("URL")}}

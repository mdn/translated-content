---
title: URLSearchParams
slug: Web/API/URLSearchParams
l10n:
  sourceCommit: 9de14917b151f7db567a65d44c2685cea754b12a
---

{{ApiRef("URL API")}} {{AvailableInWorkers}}

**`URLSearchParams`** インターフェイスは、URL のクエリー文字列の操作に役立つメソッドを定義します。

`URLSearchParams` オブジェクトは[反復可能](/ja/docs/Web/JavaScript/Reference/Iteration_protocols#反復可能プロトコル)ですので、{{jsxref("Statements/for...of", "for...of")}} 構造の中で直接使用して、キーと値のペアをクエリー文字列に現れるのと同じ順序で反復処理することができます。例えば次の 2 行は等価です。

```js
for (const [key, value] of mySearchParams) {
}
for (const [key, value] of mySearchParams.entries()) {
}
```

`URLSearchParams` は機能的には {{jsxref("Map")}} に似ていますが、反復処理を行う際には、`Map` では実装方法の関係で発生しないような[落とし穴](/ja/docs/Web/JavaScript/Reference/Iteration_protocols#反復処理時の同時進行の変更)に陥る可能性があります。

## コンストラクター

- {{domxref("URLSearchParams.URLSearchParams", 'URLSearchParams()')}}
  - : `URLSearchParams` オブジェクトを返すコンストラクターです。

## インスタンスプロパティ

- {{domxref("URLSearchParams.size", 'size')}} {{ReadOnlyInline}}
  - : 検索パラメーター項目の総数を示します。

## インスタンスメソッド

- `URLSearchParams[Symbol.iterator]()`
  - : このオブジェクトに含まれるすべてのキーと値のペアを、クエリー文字列に現れるのと同じ順序で反復処理することができる{{jsxref("Iteration_protocols","イテレーター","","nocode")}}を返します。
- {{domxref("URLSearchParams.append()")}}
  - : 指定されたキーと値のペアを新しい検索パラメーターとして追加します。
- {{domxref("URLSearchParams.delete()")}}
  - : 指定された名前と値に一致する検索パラメーターを、検索パラメーターのリストからすべて削除します。
- {{domxref("URLSearchParams.entries()")}}
  - : このオブジェクトに含まれるすべてのキーと値のペアを、クエリー文字列に現れるのと同じ順序で反復処理することができる{{jsxref("Iteration_protocols","イテレーター","","nocode")}}を返します。
- {{domxref("URLSearchParams.forEach()")}}
  - : コールバック関数を介して、このオブジェクトに含まれるすべての値を反復処理します。
- {{domxref("URLSearchParams.get()")}}
  - : 指定された検索パラメーターに対応する最初の値を返します。
- {{domxref("URLSearchParams.getAll()")}}
  - : 指定された検索パラメーターに対応するすべての値を返します。
- {{domxref("URLSearchParams.has()")}}
  - : 指定されたパラメーター、またはパラメーターと値のペアが存在するかどうかを示す論理値を返します。
- {{domxref("URLSearchParams.keys()")}}
  - : このオブジェクトに含まれるすべてのキーと値のペアのキーを反復処理する {{jsxref("Iteration_protocols","イテレーター","","nocode")}}を返します。
- {{domxref("URLSearchParams.set()")}}
  - : 指定された検索パラメーターに結び付けられた値を指定された値に設定します。複数の値が存在していた場合、他のものは削除されます。
- {{domxref("URLSearchParams.sort()")}}
  - : すべてのキーと値のペアを、キーを基準にソートします。
- {{domxref("URLSearchParams.toString()")}}
  - : URL で使用するのに適したクエリー文字列を返します。
- {{domxref("URLSearchParams.values()")}}
  - : このオブジェクトに含まれるすべてのキーと値のペアの値を反復処理する {{jsxref("Iteration_protocols","イテレーター","","nocode")}}を返します。

## 例

### URLSearchParams の使用

```js
const paramsString = "q=URLUtils.searchParams&topic=api";
const searchParams = new URLSearchParams(paramsString);

// 検索パラメーターの列挙
for (const p of searchParams) {
  console.log(p);
}

console.log(searchParams.has("topic")); // true
console.log(searchParams.has("topic", "fish")); // false
console.log(searchParams.get("topic") === "api"); // true
console.log(searchParams.getAll("topic")); // ["api"]
console.log(searchParams.get("foo") === null); // true
console.log(searchParams.append("topic", "webdev"));
console.log(searchParams.toString()); // "q=URLUtils.searchParams&topic=api&topic=webdev"
console.log(searchParams.set("topic", "More webdev"));
console.log(searchParams.toString()); // "q=URLUtils.searchParams&topic=More+webdev"
console.log(searchParams.delete("topic"));
console.log(searchParams.toString()); // "q=URLUtils.searchParams"
```

検索パラメーターはオブジェクトにすることもできます。

```js
const paramsObj = { foo: "bar", baz: "bar" };
const searchParams = new URLSearchParams(paramsObj);

console.log(searchParams.toString()); // "foo=bar&baz=bar"
console.log(searchParams.has("foo")); // true
console.log(searchParams.get("foo")); // "bar"
```

### window.location の構文解析

{{domxref("Location")}} インターフェイスは、{{domxref("URL")}} と違ってすぐに利用できる `searchParams` プロパティを提供していません。`URLSearchParams` を使用して `location.search` を構文解析できます。

```js
// ページの location が次の場合を想定:
// https://developer.mozilla.org/ja/docs/Web/API/URLSearchParams?foo=a
const paramsString = window.location.search;
const searchParams = new URLSearchParams(paramsString);
console.log(searchParams.get("foo")); // a
```

### 重複する検索パラメーター

```js
const paramStr = "foo=bar&foo=baz";
const searchParams = new URLSearchParams(paramStr);

console.log(searchParams.toString()); // "foo=bar&foo=baz"
console.log(searchParams.has("foo")); // true
console.log(searchParams.get("foo")); // bar （最初の値のみを返す）
console.log(searchParams.getAll("foo")); // ["bar", "baz"]
```

### URL の解釈なし

`URLSearchParams` コンストラクターは URL 全体を解釈しません。しかし、もし存在すれば、文字列から最初の `?` 以降を削除します。

```js
const paramsString1 = "http://example.com/search?query=%40";
const searchParams1 = new URLSearchParams(paramsString1);

console.log(searchParams1.has("query")); // false
console.log(searchParams1.has("http://example.com/search?query")); // true

console.log(searchParams1.get("query")); // null
console.log(searchParams1.get("http://example.com/search?query")); // "@" （decodeURIComponent('%40') と同じ）

const paramsString2 = "?query=value";
const searchParams2 = new URLSearchParams(paramsString2);
console.log(searchParams2.has("query")); // true

const url = new URL("http://example.com/search?query=%40");
const searchParams3 = new URLSearchParams(url.search);
console.log(searchParams3.has("query")); // true
```

### パーセントエンコーディング

`URLSearchParams` オブジェクトは、[`application/x-www-form-urlencoded` パーセントエンコードセット](https://url.spec.whatwg.org/#application-x-www-form-urlencoded-percent-encode-set)（ASCII 英数字、`*`、`-`、`.`、`_` 以外のすべてのコードポイントを含む）内の文字を[パーセントエンコード](/ja/docs/Glossary/Percent-encoding)し、U+0020 のスペースを `+` にエンコードします。ただし、パーセントエンコードを処理するのは、URL 検索パラメーターの構文全体をシリアライズまたはデシリアライズする場合だけです。個々のキーと値を操作する場合は、常にエンコードされていない版を使用します。

```js
// 文字列を構文解析して生成: パーセントエンコーディングをデコード
const params = new URLSearchParams("%24%25%26=%28%29%2B");
// すべてのキーと値を取得: デコードされた値のみを返す
console.log([...params]); // [["$%&", "()+"]]
// 個々の値を取得: デコードされたキーを使用し、デコードされた値を取得
console.log(params.get("$%&")); // "()+"
console.log(params.get("%24%25%26")); // null
// 個々の値を設定: エンコードされていないキーと値を使用
params.append("$%&$#@+", "$#&*@#()+");
// シリアライズ: パーセントエンコーディングを適用
console.log(params.toString());
// "%24%25%26=%28%29%2B&%24%25%26%24%23%40%2B=%24%23%26*%40%23%28%29%2B"
```

パーセントエンコードされたキーでキーと値のペアを追加した場合、そのキーはエンコードされていないものとして扱われ、再度エンコードされます。

```js
const params = new URLSearchParams();

params.append("%24%26", "value");
params.toString(); // "%2524%2526=value"
```

### プラス記号の温存

`URLSearchParams` コンストラクターはプラス記号 (`+`) を空白として解釈します。以下の例では、[16 進エスケープシーケンス](/ja/docs/Web/JavaScript/Reference/Lexical_grammar#16_進エスケープシーケンス) を使って、URL 検索パラメーターに格納する必要のあるバイナリーデータ（各バイトが情報を持つ）を含む文字列を模倣しています。`btoa()` でエンコードされた文字列は `+` を含んでおり、 `URLSearchParams` では温存されないことに注意してください。

```js
const rawData = "\x13à\x17@\x1F\x80";
const base64Data = btoa(rawData); // 'E+AXQB+A'

const searchParams = new URLSearchParams(`bin=${base64Data}`); // 'bin=E+AXQB+A'
const binQuery = searchParams.get("bin"); // 'E AXQB A', '+' はスペースに置き換えられる

console.log(atob(binQuery) === rawData); // false
```

動的に補間した文字列を使用して `URLSearchParams` オブジェクトを生成しないでください。代わりに、前述のようにすべての文字をそのまま解釈する `append()` メソッドを使用してください。

```js
const rawData = "\x13à\x17@\x1F\x80";
const base64Data = btoa(rawData); // 'E+AXQB+A'

const searchParams = new URLSearchParams();
searchParams.append("bin", base64Data); // 'bin=E%2BAXQB%2BA'
const binQuery = searchParams.get("bin"); // 'E+AXQB+A'

console.log(atob(binQuery) === rawData); // true
```

### URL.searchParams との相互作用

{{domxref("URL.searchParams")}} プロパティは、URL の {{domxref("URL.search", "search")}} 文字列を `URLSearchParams` オブジェクトとして公開します。この `URLSearchParams` を更新すると、URL の `search` はシリアライズされた値で更新されます。ただし、`URL.search` は `URLSearchParams` と比較してエンコードする文字の一部が異なり、スペースを `+`ではなく `%20` としてエンコードします。そのため予想外の相互作用が発生することがあります。同じ値を指定して更新した場合でも、`searchParams` を更新すると URL のシリアライズ結果が変わることがあります。

```js
const url = new URL("https://example.com/?a=b ~");
console.log(url.href); // "https://example.com/?a=b%20~"
console.log(url.searchParams.toString()); // "a=b+%7E"
// 何もしないはずだが、クエリーを searchParams のシリアライズ結果に変更する
url.searchParams.sort();
console.log(url.href); // "https://example.com/?a=b+%7E"

const url2 = new URL("https://example.com?search=1234&param=my%20param");
console.log(url2.search); // "?search=1234&param=my%20param"
url2.searchParams.delete("search");
console.log(url2.search); // "?param=my+param"
```

### 空の値と値なし

`URLSearchParams` は `=` の後に何もないパラメーターと、`=` もないパラメーターの区別をしません。

```js
const emptyVal = new URLSearchParams("foo=&bar=baz");
console.log(emptyVal.get("foo")); // '' を返す
const noEquals = new URLSearchParams("foo&bar=baz");
console.log(noEquals.get("foo")); // これも '' を返す
console.log(noEquals.toString()); // 'foo=&bar=baz'
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`URLSearchParams` のポリフィル (`core-js`)](https://core-js.io/docs/features/web-standards/url)
- {{domxref("URL")}} インターフェイス。
- [Google Developers: URLSearchParams を使用した簡単な URL 操作](https://developer.chrome.com/blog/urlsearchparams/) (英語)

---
title: "Window: fetch() メソッド"
short-title: fetch()
slug: Web/API/Window/fetch
l10n:
  sourceCommit: 95a197a1ae461ae1413824c702c99812ed2e42a6
---

{{APIRef("Fetch API")}}

**`fetch()`** は {{domxref("Window")}} インターフェイスのメソッドで、ネットワークからリソースを取得するプロセスを開始し、レスポンスが利用できるようになったら履行されるプロミスを返します。

このプロミスは、そのリクエストに対するレスポンスを表す {{domxref("Response")}} で解決します。

`fetch()` のプロミスは、ネットワークエラーが発生した場合（普通は権限の問題があったときなど）のみ拒否されます。
`fetch()` のプロミスは、サーバーがエラーを示す HTTP ステータスコード（`404`、`504` など）を返しても拒否されません。
代わりに、 `then()` ハンドラーで {{domxref("Response.ok")}} や {{domxref("Response.status")}} プロパティをチェックする必要があります。

`fetch()` メソッドは取得するリソースのディレクティブではなく、[コンテンツセキュリティポリシー](/ja/docs/Web/HTTP/Reference/Headers/Content-Security-Policy)の `connect-src` ディレクティブによって制御されます。

> [!NOTE]
> `fetch()` メソッドの引数は {{domxref("Request.Request","Request()")}} コンストラクターと全く同じです。

## 構文

```js-nolint
fetch(resource)
fetch(resource, options)
```

### 引数

- `resource`
  - : 取得したいリソースを定義します。以下のどちらかが使用できます。
    - 文字列または{{Glossary("stringifier", "文字列化")}}できるその他のオブジェクト（{{domxref("URL")}} オブジェクトを含む）。取得したいリソースの直接の URL を含む文字列です。この URL は、文書内の {{domxref("Node.baseURI", "baseURI")}}、ワーカーコンテキストでは {{domxref("WorkerGlobalScope.location")}} となります。
    - {{domxref("Request")}} オブジェクト。

- `options` {{optional_inline}}
  - : リクエストに適用する独自の設定を含む {{domxref("RequestInit")}} オブジェクトです。

### 返値

{{jsxref("Promise")}} で、 {{domxref("Response")}} オブジェクトに解決します。

### 例外

- `AbortError` {{domxref("DOMException")}}
  - : {{domxref("AbortController")}} の {{domxref("AbortController.abort", "abort()")}} メソッドの呼び出しによりリクエストが中止された場合。
- `NotAllowedError` {{domxref("DOMException")}}
  - : [プライベートステートトークン API](/ja/docs/Web/API/Private_State_Token_API) の操作が、仕様上、{{httpheader('Permissions-Policy/private-state-token-issuance','private-state-token-issuance')}} または {{httpheader('Permissions-Policy/private-state-token-redemption','private-state-token-redemption')}} の[権限ポリシー](/ja/docs/Web/HTTP/Guides/Permissions_Policy)によって明示的に禁止されており、かつ `privateToken` オプションが指定され、許可されていない `privateToken.operation` 型が含まれている場合に発生します。
- `TimeoutError` {{domxref("DOMException")}}
  - : {{domxref("AbortSignal.timeout_static", "AbortSignal.timeout()")}} を使用して作成されたシグナルのタイムアウトが経過したため、リクエストが中止された場合。
- {{jsxref("TypeError")}}
  - : 以下の理由で発生する可能性があります。
    - リクエストされた URL が無効である。
    - リクエストされた URL に資格情報（ユーザー名とパスワード）が含まれている。
    - `options` の値として渡された {{domxref("RequestInit")}} オブジェクトに、無効な値を持つプロパティが含まれている。
    - リクエストがブロックされている（例えば、[コンテンツセキュリティポリシー](/ja/docs/Web/HTTP/Guides/CSP)または[混在コンテンツ](/ja/docs/Web/Security/Defenses/Mixed_content)による場合）。
    - ネットワークエラーが発生している（例えば、端末がネットワークに接続していない場合）。
    - メソッドが `GET` または `HEAD` で、リクエストに本体がある場合（`body` オプションが `null` 以外の値に設定されているか、`resource` が本体を持つ `Request` の場合）。
    - `body` オプションが {{domxref("ReadableStream")}} で、次のいずれかに該当する場合。
      - `duplex` オプションが設定されていない。
      - `mode` オプションが `no-cors` である。
      - `keepalive` オプションが `true` である。
      - ストリームが[ロックまたは妨害されている](/ja/docs/Web/API/Fetch_API/Using_Fetch#ロックされ妨害されたストリーム)。
      - サーバーへの接続に HTTP/1.x を使用している。
      - サーバーが {{httpstatus("303")}}以外のリダイレクトで応答し、[`redirect`](/ja/docs/Web/API/RequestInit#redirect) オプションが既定値の `follow` である。
      - ストリームが {{jsxref("Uint8Array")}} ではないチャンクを生成する。
      - リクエスト送信中にストリームでエラーが発生する。
    - `privateToken` オプションが指定され、`privateToken.operation` の型が `send-redemption-record` であるにもかかわらず、`privateToken.issuers` 配列が空または未設定であるか、指定された `issuers` のうち 1 つ以上が信頼できない HTTPS URLである場合。

## 例

[フェッチリクエストの例](https://github.com/mdn/dom-examples/tree/main/fetch/fetch-request)（[フェッチリクエストのライブ版](https://mdn.github.io/dom-examples/fetch/fetch-request/)を参照）では、 {{domxref("Request")}} オブジェクトを関連するコンストラクターで作成しています。
その後で `fetch()` を呼び出して取得しています。
画像を読み取っているため、レスポンスで {{domxref("Response.blob()")}} を実行して正しい MIME タイプを指定して正しく扱われるようにし、オブジェクト URL を作成して {{htmlelement("img")}} 要素に追加して表示させています。

```js
const myImage = document.querySelector("img");

const myRequest = new Request("flowers.jpg");

window
  .fetch(myRequest)
  .then((response) => {
    if (!response.ok) {
      throw new Error(`HTTP error! Status: ${response.status}`);
    }

    return response.blob();
  })
  .then((response) => {
    myImage.src = URL.createObjectURL(response);
  });
```

[Fetch Request with init の例](https://github.com/mdn/dom-examples/tree/main/fetch/fetch-request-with-init)（[Fetch Request init のライブ版](https://mdn.github.io/dom-examples/fetch/fetch-request-with-init/)）では上記の内容に加えて、`fetch()` を呼び出すとき、初期化オブジェクト `init` を渡しています。
この場合、{{HTTPHeader("Cache-Control")}} 値を設定することで、どのようなキャッシュレスポンスであれば問題ないかを示すことができます。

```js
const myImage = document.querySelector("img");
const reqHeaders = new Headers();

// キャッシュされたレスポンスは、それが 1 週間以上前のものでなければ問題ない
reqHeaders.set("Cache-Control", "max-age=604800");

const options = {
  headers: reqHeaders,
};

// init をヘッダーと一緒に "options" オブジェクトとして渡す
const req = new Request("flowers.jpg", options);

fetch(req).then((response) => {
  // …
});
```

同様に `init` オブジェクトを `Request` コンストラクターに渡しても、同じ効果が得られます。

```js
const req = new Request("flowers.jpg", options);
```

`init` の `headers` でオブジェクトリテラルを使用することもできます。

```js
const options = {
  headers: {
    "Cache-Control": "max-age=60480",
  },
};

const req = new Request("flowers.jpg", options);
```

「[fetch の使用方法](/ja/docs/Web/API/Fetch_API/Using_Fetch)」の記事では、`fetch()` の使用例をさらに詳しく提供しています。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("WorkerGlobalScope.fetch()")}}
- [フェッチ API](/ja/docs/Web/API/Fetch_API)
- [サービスワーカー API](/ja/docs/Web/API/Service_Worker_API)
- [HTTP アクセス制御 (CORS)](/ja/docs/Web/HTTP/Guides/CORS)
- [HTTP](/ja/docs/Web/HTTP)

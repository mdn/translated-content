---
title: "WorkerGlobalScope: fetch() メソッド"
slug: Web/API/WorkerGlobalScope/fetch
l10n:
  sourceCommit: 95a197a1ae461ae1413824c702c99812ed2e42a6
---

{{APIRef("Fetch API")}}{{AvailableInWorkers("worker")}}

**`fetch()`** は {{domxref("WorkerGlobalScope")}} インターフェイスのメソッドで、ネットワークからリソースをフェッチする処理を開始し、レスポンスが利用可能になると履行されるプロミスを返します。

このプロミスは、リクエストに対するレスポンスを表す {{domxref("Response")}} オブジェクトで解決します。

`fetch()` のプロミスは、リクエストを送る URL の書式が不正だったり、ネットワークエラーが発生したりなど、リクエストに失敗したときのみ拒否されます。
`fetch()` のプロミスは、サーバーがエラーを表す HTTP ステータスコード (`404` や `504` など) で応答した場合は拒否されません。
かわりに、`then()` のハンドラーは {{domxref("Response.ok")}} や {{domxref("Response.status")}} プロパティをチェックしなければなりません。

`fetch()` メソッドは、取得しようとしているリソースのディレクティブではなく、[コンテンツセキュリティポリシー](/ja/docs/Web/HTTP/Reference/Headers/Content-Security-Policy) の `connect-src` ディレクティブにより制御されます。

> [!NOTE]
> `fetch()` メソッドの引数は、{{domxref("Request.Request","Request()")}} コンストラクターの引数と同一です。

## 構文

```js-nolint
fetch(resource)
fetch(resource, options)
```

### 引数

- `resource`
  - : フェッチしたいリソースを定義します。以下を指定できます。
    - フェッチしたいリソースの URL を表す文字列または{{Glossary("stringifier", "文字列化子")}}を持つその他のオブジェクト ({{domxref("URL")}} オブジェクトなど)。この URL には、ベース URL (ウィンドウコンテキストでは文書の {{domxref("Node.baseURI", "baseURI")}}、ワーカーコンテキストでは {{domxref("WorkerGlobalScope.location")}}) からの相対 URL も使用できます。
    - {{domxref("Request")}} オブジェクト

- `options` {{optional_inline}}
  - : リクエストに適用したいカスタム設定をすべて格納した {{domxref("RequestInit")}} オブジェクトです。

### 返値

{{domxref("Response")}} オブジェクトで解決する {{jsxref("Promise")}} です。

### 例外

- `AbortError` {{domxref("DOMException")}}
  - : リクエストは {{domxref("AbortController")}} の {{domxref("AbortController.abort", "abort()")}} メソッドの呼び出しにより中止されました。
- `NotAllowedError` {{domxref("DOMException")}}
  - : [プライベートステートトークン API](/ja/docs/Web/API/Private_State_Token_API) の操作が、仕様上、{{httpheader('Permissions-Policy/private-state-token-issuance','private-state-token-issuance')}} または {{httpheader('Permissions-Policy/private-state-token-redemption','private-state-token-redemption')}} の[権限ポリシー](/ja/docs/Web/HTTP/Guides/Permissions_Policy)によって明示的に禁止されており、かつ `privateToken` オプションが指定され、許可されていない `privateToken.operation` 型が含まれている場合に発生します。
- `TimeoutError` {{domxref("DOMException")}}
  - : {{domxref("AbortSignal.timeout_static", "AbortSignal.timeout()")}} を使用して作成されたシグナルのタイムアウトが経過したため、リクエストが中止された場合。
- {{jsxref("TypeError")}}
  - : フェッチ操作を行えなかったときのエラーです。
    このエラーが起こりうる理由の一覧は、{{domxref("Window.fetch()")}} の例外を参照してください。

## 例

例は {{domxref("Window.fetch", "fetch()")}} を参照してください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("Window.fetch()")}}
- [フェッチ API](/ja/docs/Web/API/Fetch_API)
- [サービスワーカー API](/ja/docs/Web/API/Service_Worker_API)
- [オリジン間リソース共有 (CORS)](/ja/docs/Web/HTTP/Guides/CORS)
- [HTTP](/ja/docs/Web/HTTP)

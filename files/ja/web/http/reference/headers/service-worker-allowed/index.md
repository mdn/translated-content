---
title: Service-Worker-Allowed ヘッダー
short-title: Service-Worker-Allowed
slug: Web/HTTP/Reference/Headers/Service-Worker-Allowed
l10n:
  sourceCommit: 7f6778934020a9b5b82b4dd8ca79a99bc9950c2a
---

HTTP の **`Service-Worker-Allowed`** {{Glossary("response header", "レスポンスヘッダー")}}は、サービスワーカーのデフォルトの `scope` に対するパスの制限を広げるために使用されます。

デフォルトでは、サービスワーカー登録の [`scope`](/ja/docs/Web/API/ServiceWorkerContainer/register#scope) は、サービスワーカーのスクリプトが置かれているディレクトリーです。
例えば、スクリプト `sw.js` が `/js/sw.js` に置かれている場合、デフォルトでは `/js/` 配下の URL しか制御できません。
サーバーは `Service-Worker-Allowed` ヘッダーを使用して、サービスワーカーが自身のディレクトリーの外にある URL を制御できるようにすることができます。

サービスワーカーは、そのスコープ内のすべてのネットワークリクエストを横取りするため、必要でない限り、過度に広いスコープの使用は避けるべきです。

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">ヘッダー種別</th>
      <td>{{Glossary("Response header", "レスポンスヘッダー")}}</td>
    </tr>
  </tbody>
</table>

## 構文

```http
Service-Worker-Allowed: <scope>
```

## ディレクティブ

- `<scope>`
  - : サービスワーカーの登録スコープ、つまりサービスワーカーが制御できる URL の範囲を定義する URL を表す文字列です。

## 例

### Service-Worker-Allowed を使用してサービスワーカーのスコープを広げる

以下の JavaScript の例は `example.com/product/index.html` に含まれており、`example.com/` 配下のすべてのリソースに適用されるスコープで[サービスワーカーを登録](/ja/docs/Web/API/ServiceWorkerContainer/register)しようとしています。

```js
navigator.serviceWorker.register("./sw.js", { scope: "/" }).then(
  (registration) => {
    console.log("Install succeeded, scoped to '/'", registration);
  },
  (error) => {
    console.error(`Service worker registration failed: ${error}`);
  },
);
```

サービスワーカーのスクリプトリソースリクエスト（`./sw.js`）に対する HTTP レスポンスには、`/` に設定された `Service-Worker-Allowed` ヘッダーが含まれています。

```http
HTTP/1.1 200 OK
Date: Mon, 16 Dec 2024 14:37:20 GMT
Service-Worker-Allowed: /

// sw.js contents…
```

サーバーがこのヘッダーを設定しない場合、`scope` オプション（`{ scope: "/" }`）がサービスワーカーのスクリプトが置かれているディレクトリー（`/product/sw.js`）よりも広いスコープを要求しているため、サービスワーカーの登録は失敗します。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{HTTPHeader("Service-Worker")}} ヘッダー
- [サービスワーカー API](/ja/docs/Web/API/Service_Worker_API)
- {{domxref("ServiceWorkerRegistration")}}
- _サービスワーカーの使用_ の[サービスワーカーの登録に失敗する理由](/ja/docs/Web/API/Service_Worker_API/Using_Service_Workers#サービスワーカーの登録に失敗する理由)

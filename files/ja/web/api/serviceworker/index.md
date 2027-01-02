---
title: ServiceWorker
slug: Web/API/ServiceWorker
l10n:
  sourceCommit: 3e543cdfe8dddfb4774a64bf3decdcbab42a4111
---

{{securecontext_header}}{{APIRef("Service Workers API")}}{{AvailableInWorkers}}

**`ServiceWorker`** は[サービスワーカー API](/ja/docs/Web/API/Service_Worker_API) のインターフェイスで、サービスワーカーへの参照を提供します。複数の{{glossary("browsing context", "閲覧コンテキスト")}}（ページ、ワーカーなど）を、それぞれ一意の `ServiceWorker` オブジェクトを介して同じサービスワーカーに関連付けることができます。

`ServiceWorker` オブジェクトは、次のプロパティを通じて取得できます。

- {{domxref("ServiceWorkerRegistration.active")}}
- {{domxref("ServiceWorkerGlobalScope.serviceWorker")}}
- {{domxref("ServiceWorkerContainer.controller")}} — サービスワーカーが `activating` または `activated` 状態の場合
- {{domxref("ServiceWorkerRegistration.installing")}} — サービスワーカーが `installing` 状態の場合
- {{domxref("ServiceWorkerRegistration.waiting")}} — サービスワーカーが `installed` 状態の場合

{{domxref("ServiceWorker.state")}} プロパティと [`statechange` イベント](/ja/docs/Web/API/ServiceWorker/statechange_event)を使って、関連付けられたサービスワーカーのライフサイクル状態を確認し、その変化を監視できます。関連するライフサイクルイベントである [`install`](/ja/docs/Web/API/ServiceWorkerGlobalScope/install_event) や [`activate`](/ja/docs/Web/API/ServiceWorkerGlobalScope/activate_event) は、サービスワーカー自体で発生します。

サービスワーカーでは、対応している場合、[`import`](/ja/docs/Web/JavaScript/Reference/Statements/import) を使って[ECMAScript モジュール](/ja/docs/Web/JavaScript/Guide/Modules)を静的にインポートできます。仕様では動的インポートが許可されていないため、[`import()`](/ja/docs/Web/JavaScript/Reference/Operators/import) を呼び出すと例外が発生します。

ブラウザーによっては、サービスワーカーを `Window` スコープでのみ登録できます。これは、`ServiceWorker` オブジェクトが {{domxref("DedicatedWorkerGlobalScope")}} および {{domxref("SharedWorkerGlobalScope")}} に公開されないためです。詳細は[ブラウザーの互換性](#browser_compatibility)を確認してください。

{{InheritanceDiagram}}

## インスタンスプロパティ

_`ServiceWorker` インターフェイスは、親となる {{domxref("EventTarget")}} からプロパティを継承しています。_

- {{domxref("ServiceWorker.scriptURL")}} {{ReadOnlyInline}}
  - : {{domxref("ServiceWorkerRegistration")}} の一部として定義された `ServiceWorker` のスクリプト URL をシリアライズしたものを返します。この URL は、その `ServiceWorker` を登録した文書と同一オリジン上になければなりません。
- {{domxref("ServiceWorker.state")}} {{ReadOnlyInline}}
  - : このサービスワーカーの状態を返します。`parsed`、`installing`、`installed`、`activating`、`activated`、`redundant` のいずれかの値です。

## インスタンスメソッド

_`ServiceWorker` インターフェイスは、親となる {{domxref("EventTarget")}} からメソッドを継承しています。_

- {{domxref("ServiceWorker.postMessage()")}}
  - : メッセージをこのサービスワーカーへ送信します。このメッセージは、あらゆる[構造化クローン可能な](/ja/docs/Web/API/Web_Workers_API/Structured_clone_algorithm) JavaScript オブジェクトにすることができます。このメッセージは、サービスワーカーのグローバルスコープの {{domxref("ServiceWorkerGlobalScope.message_event", "message")}} イベントを使用して送信されます。

## イベント

- {{domxref("ServiceWorker.statechange_event", "statechange")}}
  - : {{domxref("ServiceWorker.state")}} が変化したときに発生します。

- {{domxref("ServiceWorker.error_event", "error")}}
  - : `ServiceWorker` オブジェクト内でエラーが起きたときに発生します。

## 例

このコードスニペットは、[サービスワーカーの登録イベントサンプル](https://github.com/GoogleChrome/samples/blob/gh-pages/service-worker/registration-events/index.html)（[ライブデモ](https://googlechrome.github.io/samples/service-worker/registration-events/)）に掲載されています。このコードは、{{domxref("ServiceWorker.state")}} の変化を待ち受け、その値を返しています。

```js
if ("serviceWorker" in navigator) {
  navigator.serviceWorker
    .register("service-worker.js", {
      scope: "./",
    })
    .then((registration) => {
      let serviceWorker;
      if (registration.installing) {
        serviceWorker = registration.installing;
        document.querySelector("#kind").textContent = "installing";
      } else if (registration.waiting) {
        serviceWorker = registration.waiting;
        document.querySelector("#kind").textContent = "waiting";
      } else if (registration.active) {
        serviceWorker = registration.active;
        document.querySelector("#kind").textContent = "active";
      }
      if (serviceWorker) {
        // logState(serviceWorker.state);
        serviceWorker.addEventListener("statechange", (e) => {
          // logState(e.target.state);
        });
      }
    })
    .catch((error) => {
      // 登録時に何か問題が発生した。service-worker.js ファイルが利用できないか、
      // 構文エラーが含まれている可能性がある。
    });
} else {
  // 現在のブラウザーはサービスワーカーに対応していない。
  // おそらく、古すぎるか、保護されたコンテキストにない。
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [The Offline Cookbook](https://web.dev/articles/offline-cookbook)<sup>(英語)</sup>（サービスワーカー）
- [サービスワーカーの使用](/ja/docs/Web/API/Service_Worker_API/Using_Service_Workers)
- [サービスワーカーの基本コード例](https://github.com/mdn/dom-examples/tree/main/service-worker/simple-service-worker)
- [ウェブワーカーの使用](/ja/docs/Web/API/Web_Workers_API/Using_web_workers)

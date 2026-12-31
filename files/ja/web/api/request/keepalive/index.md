---
title: "Request: keepalive プロパティ"
short-title: keepalive
slug: Web/API/Request/keepalive
l10n:
  sourceCommit: 95a197a1ae461ae1413824c702c99812ed2e42a6
---

{{APIRef("Fetch API")}}{{AvailableInWorkers}}

**`keepalive`** は {{domxref("Request")}} インターフェイスの読み取り専用プロパティで、リクエストを開始したページがリクエストの完了前にアンロードされた場合でもブラウザーがリクエストを維持するかどうかを示す論理値を返します。

これにより、例えば、ユーザーがページから離れたり閉じたりした場合でも、 {{domxref('Window.fetch','fetch()')}} リクエストによってセッションの終わりに分析データを送信することができます。
これは、同じ目的で {{domxref("Navigator.sendBeacon()")}} を使用するよりも、[`POST`](/ja/docs/Web/HTTP/Reference/Methods/POST) 以外の HTTP メソッドを使用できる、リクエストプロパティをカスタマイズできる、フェッチのプロミス ({{jsxref("Promise")}}) の履行を介してサーバーレスポンスにアクセスできる、といった利点があります。

## 値

論理値で、このリクエストの `keepalive` の状態を示します。

## 例

### keepalive を指定してリクエストを作成

次のスニペットでは、新しいリクエストを {{domxref("Request.Request", "Request()")}} コンストラクターで `keepalive` を `true` に設定して作成してから、変数へそのリクエストの `keepalive` の値を保存します。

```js
const options = {
  keepalive: true,
};

const myRequest = new Request("flowers.jpg", options);
let myKeepAlive = myRequest.keepalive; // true
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [サービスワーカー API](/ja/docs/Web/API/Service_Worker_API)
- [HTTP アクセス制御 (CORS)](/ja/docs/Web/HTTP/Guides/CORS)
- [HTTP](/ja/docs/Web/HTTP)

---
title: Sec-WebSocket-Key ヘッダー
short-title: Sec-WebSocket-Key
slug: Web/HTTP/Reference/Headers/Sec-WebSocket-Key
l10n:
  sourceCommit: dc788bf0ea36cb1ebe809c82aaae2c77cb3e18c0
---

HTTP の **`Sec-WebSocket-Key`** {{glossary("request header", "リクエストヘッダー")}}は、[WebSocket](/ja/docs/Web/API/WebSockets_API) の接続確立[ハンドシェイク](/ja/docs/Web/API/WebSockets_API/Writing_WebSocket_servers#websocket_ハンドシェイク)において、クライアント（ユーザーエージェント）が、HTTP クライアントを WebSocket になるようアップグレードするリクエストを「本当に望んでいる」ことを確認できるようにするために使用されます。

キーの値は WebSocket 仕様で定義されたアルゴリズムを使用して計算されるため、これは_セキュリティを提供しません_。
代わりに、WebSocket でないクライアントが意図せず、または誤用によって WebSocket 接続をリクエストすることを防ぐのに役立ちます。

このヘッダーは、スクリプトが WebSocket を開くときにユーザーエージェントによって自動的に追加されます。{{domxref("Window/fetch", "fetch()")}} や {{domxref("XMLHttpRequest.setRequestHeader()")}} メソッドを使用して追加することはできません。

サーバーの {{HTTPHeader("Sec-WebSocket-Accept")}} レスポンスヘッダーには、指定されたキーの値に基づいて計算された値が含まれているべきです。
ユーザーエージェントは、接続を確認する前にこれを検証できます。

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">ヘッダー種別</th>
      <td>{{Glossary("Request header", "リクエストヘッダー")}}</td>
    </tr>
    <tr>
      <th scope="row">{{Glossary("Forbidden request header", "禁止リクエストヘッダー")}}</th>
      <td>はい（<code>Sec-</code> プレフィックス）</td>
    </tr>
  </tbody>
</table>

## 構文

```http
Sec-WebSocket-Key: <key>
```

## ディレクティブ

- `<key>`
  - : アップグレードのためのこのリクエストのキーです。
    これは、base64 エンコードされ、同型エンコードされた、ランダムに選択された16 バイトの {{Glossary("Nonce", "ノンス")}}です。
    ユーザーエージェントは、WebSocket 接続を開始するときにこれを追加します。

## 例

### WebSocket 接続確立ハンドシェイク

クライアントは次のようなリクエストで WebSocket ハンドシェイクを開始します。
これは HTTP の `GET` リクエスト（HTTP/1.1 以降）として始まり、`Sec-WebSocket-Key` に加えて、HTTP から WebSocket 接続へのアップグレードの意図を示す {{httpheader("Upgrade")}} ヘッダーが含まれていることに注意してください。

```http
GET /chat HTTP/1.1
Host: example.com:8000
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
```

サーバーからのレスポンスには、リクエストの `Sec-WebSocket-Key` ヘッダーから計算された値を持つ `Sec-WebSocket-Accept` ヘッダーが含まれているべきであり、接続を WebSocket 接続へアップグレードする意図を確認します。

```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{HTTPHeader("Sec-WebSocket-Accept")}}
- {{HTTPHeader("Sec-WebSocket-Version")}}
- {{HTTPHeader("Sec-WebSocket-Protocol")}}
- {{HTTPHeader("Sec-WebSocket-Extensions")}}
- [WebSocket ハンドシェイク](/ja/docs/Web/API/WebSockets_API/Writing_WebSocket_servers#websocket_ハンドシェイク)（WebSocket サーバーを書く）
- [HTTP プロトコルアップグレード機構](/ja/docs/Web/HTTP/Guides/Protocol_upgrade_mechanism)

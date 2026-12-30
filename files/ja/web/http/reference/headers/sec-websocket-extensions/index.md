---
title: Sec-WebSocket-Extensions ヘッダー
short-title: Sec-WebSocket-Extensions
slug: Web/HTTP/Reference/Headers/Sec-WebSocket-Extensions
l10n:
  sourceCommit: ad5b5e31f81795d692e66dadb7818ba8b220ad15
---

HTTP の **Sec-WebSocket-Extensions** {{glossary("request header", "リクエストヘッダー")}}および{{glossary("response header", "レスポンスヘッダー")}}は、[WebSocket](/ja/docs/Web/API/WebSockets_API) の接続確立[ハンドシェイク](/ja/docs/Web/API/WebSockets_API/Writing_WebSocket_servers#websocket_ハンドシェイク)において、クライアントとサーバーが使用するプロトコル拡張を交渉するために使用されます。

リクエストでは、このヘッダーはウェブアプリケーションが使用したい拡張を 1 つ以上、優先順に指定します。
これらは複数のヘッダーとして追加することも、単一のヘッダーにカンマ区切りの値として追加することもできます。
各拡張には 1 つ以上のパラメーターを指定することもでき、それらは拡張の後にセミコロン区切りの値として列挙されます。

レスポンスでは、このヘッダーは 1 回だけ現れることができ、クライアントの希望の中からサーバーが選択した拡張を指定します。
この値は、リクエストヘッダーで提供されたリストの中で、サーバーが対応している最初の拡張でなければなりません。

リクエストヘッダーは、ブラウザーの能力に基づいてブラウザーによって自動的に追加され、`WebSocket` の作成時にコンストラクターへ渡されるパラメーターには依存しません。

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">ヘッダー種別</th>
      <td>{{Glossary("Request header", "リクエストヘッダー")}}, {{Glossary("Response header", "レスポンスヘッダー")}}</td>
    </tr>
    <tr>
      <th scope="row">{{Glossary("Forbidden request header", "禁止リクエストヘッダー")}}</th>
      <td>はい（<code>Sec-</code> プレフィックス）</td>
    </tr>
  </tbody>
</table>

## 構文

```http
Sec-WebSocket-Extensions: <extensions>
```

## ディレクティブ

- `<extensions>`
  - : 要求する（または、サーバーが対応に同意する）拡張のカンマ区切りリストです。
    これらは通常、[IANA WebSocket Extension Name Registry](https://www.iana.org/assignments/websocket/websocket.xml#extension-name) から選択されます（カスタム拡張も使用できます）。
    パラメーターを取る拡張は、セミコロンで区切ります。

## 例

### WebSocket 接続確立ハンドシェイク

以下の HTTP リクエストは、クライアントが `permessage-deflate` 拡張（`client_max_window_bits` パラメーター付き）と `bbf-usp-protocol` 拡張に対応している場合の接続確立ハンドシェイクを示しています。

```http
GET /chat HTTP/1.1
Host: example.com:8000
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
Sec-WebSocket-Extensions: permessage-deflate; client_max_window_bits, bbf-usp-protocol
```

拡張ごとに別々のヘッダーを使った以下のリクエストも同等です。

```http
GET /chat HTTP/1.1
Host: example.com:8000
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
Sec-WebSocket-Extensions: permessage-deflate; client_max_window_bits
Sec-WebSocket-Extensions: bbf-usp-protocol
```

以下のレスポンスは、サーバーが `permessage-deflate` 拡張に対応することを示すために送信される場合があります。

```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=
Sec-WebSocket-Extensions: permessage-deflate
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{HTTPHeader("Sec-WebSocket-Accept")}}
- {{HTTPHeader("Sec-WebSocket-Key")}}
- {{HTTPHeader("Sec-WebSocket-Version")}}
- {{HTTPHeader("Sec-WebSocket-Protocol")}}
- [WebSocket ハンドシェイク](/ja/docs/Web/API/WebSockets_API/Writing_WebSocket_servers#websocket_ハンドシェイク)と[サブプロトコル](/ja/docs/Web/API/WebSockets_API/Writing_WebSocket_servers#subprotocols)（WebSocket サーバーを書く）

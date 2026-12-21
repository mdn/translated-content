---
title: Sec-WebSocket-Version ヘッダー
short-title: Sec-WebSocket-Version
slug: Web/HTTP/Reference/Headers/Sec-WebSocket-Version
l10n:
  sourceCommit: ad5b5e31f81795d692e66dadb7818ba8b220ad15
---

HTTP の **`Sec-WebSocket-Version`** {{glossary("request header", "リクエストヘッダー")}}および{{glossary("response header", "レスポンスヘッダー")}}は、[WebSocket](/ja/docs/Web/API/WebSockets_API) の接続確立[ハンドシェイク](/ja/docs/Web/API/WebSockets_API/Writing_WebSocket_servers#websocket_ハンドシェイク)において、クライアントが対応している WebSocket プロトコルと、リクエストで指定されたバージョンにサーバーが対応して_いない_場合にサーバーが対応しているプロトコルバージョンを示すために使用されます。

このヘッダーはリクエストに 1 回だけ現れることができ、ウェブアプリケーションが使用している WebSocket のバージョンを指定します。
執筆時点でのプロトコルの現在のバージョンは 13 です。
このヘッダーは、{{domxref("WebSocket")}} 接続が確立されるときにユーザーエージェントによってリクエストに自動的に追加されます。

サーバーは、このバージョンを使ってプロトコルを理解できるかどうかを判断します。
サーバーがそのバージョンに対応していない場合、またはハンドシェイク内のいずれかのヘッダーが理解できないか値が正しくない場合、サーバーはステータス {{httpstatus("400", "400 Bad Request")}} のレスポンスを送信し、直ちにソケットを閉じるべきです。
また、`400` レスポンスに `Sec-WebSocket-Version` を含め、対応しているバージョンを列挙するべきです。
バージョンは、個別のヘッダーで指定することも、単一のヘッダーにカンマ区切りの値として指定することもできます。

サーバーがクライアントの指定したバージョンを理解できる場合、このヘッダーをレスポンスで送信するべきではありません。

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">ヘッダー種別</th>
      <td>{{Glossary("Response header", "レスポンスヘッダー")}}</td>
    </tr>
    <tr>
      <th scope="row">{{Glossary("Forbidden request header", "禁止リクエストヘッダー")}}</th>
      <td>はい（<code>Sec-</code> プレフィックス）</td>
    </tr>
  </tbody>
</table>

## 構文

リクエスト

```http
Sec-WebSocket-Version: <version>
```

レスポンス（エラーの場合のみ）:

```http
Sec-WebSocket-Version: <server-supported-versions>
```

## ディレクティブ

- `<version>`
  - : クライアントがサーバーとの通信に使用したい WebSocket プロトコルのバージョンです。
    この番号は、[IANA WebSocket Version Number Registry](https://www.iana.org/assignments/websocket/websocket.xml#version-number) に記載されている中で可能な限り最新のバージョンであるべきです。
    WebSocket プロトコルの最新の最終バージョンはバージョン 13 です。
- `<server-supported-versions>`
  - : エラー時に、サーバーが対応している WebSocket プロトコルバージョンのカンマ区切りリストです。
    `<version>` に対応している場合、このヘッダーはレスポンスで送信されません。

## 例

### WebSocket 接続確立ハンドシェイク

クライアントが対応しているバージョンは、最初の `WebSocket` [ハンドシェイクリクエスト](/ja/docs/Web/API/WebSockets_API/Writing_WebSocket_servers#websocket_ハンドシェイク)で指定されます。
現在のプロトコルでは、以下に示すようにバージョンは "13" です。

```http
GET /chat HTTP/1.1
Host: example.com:8000
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
```

サーバーがプロトコルのバージョン 13 に対応している場合、`Sec-WebSocket-Version` はレスポンスに現れません。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{HTTPHeader("Sec-WebSocket-Accept")}}
- {{HTTPHeader("Sec-WebSocket-Key")}}
- {{HTTPHeader("Sec-WebSocket-Protocol")}}
- {{HTTPHeader("Sec-WebSocket-Extensions")}}
- [WebSocket ハンドシェイク](/ja/docs/Web/API/WebSockets_API/Writing_WebSocket_servers#websocket_ハンドシェイク)（WebSocket サーバーを書く）


---
title: Sec-WebSocket-Accept ヘッダー
short-title: Sec-WebSocket-Accept
slug: Web/HTTP/Reference/Headers/Sec-WebSocket-Accept
l10n:
  sourceCommit: 7f6778934020a9b5b82b4dd8ca79a99bc9950c2a
---

HTTP の **`Sec-WebSocket-Accept`** {{glossary("response header", "レスポンスヘッダー")}}は、[WebSocket](/ja/docs/Web/API/WebSockets_API) の接続確立[ハンドシェイク](/ja/docs/Web/API/WebSockets_API/Writing_WebSocket_servers#websocket_ハンドシェイク)において、サーバーが WebSocket 接続へのアップグレードを受け入れる意思があることを示すために使用されます。

このヘッダーはレスポンスに 1 回までしか現れてはならず、そのディレクティブ値は、対応するリクエストで送信された {{HTTPHeader("Sec-WebSocket-Key")}} リクエストヘッダーから計算されます。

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
Sec-WebSocket-Accept: <hashed key>
```

## ディレクティブ

- `<hashed key>`
  - : {{HTTPHeader("Sec-WebSocket-Key")}} ヘッダーが提供された場合、このヘッダーの値は、キーの値に文字列 `258EAFA5-E914-47DA-95CA-C5AB0DC85B11` を連結し、その連結した文字列の [SHA-1](https://en.wikipedia.org/wiki/SHA-1) ハッシュを取ることで計算されます。その結果は 20 バイトの値になります。
    その値を [base64](/ja/docs/Glossary/Base64) エンコードして、このプロパティの値が得られます。

## 例

### WebSocket 接続確立ハンドシェイク

クライアントは次のようなリクエストで WebSocket ハンドシェイクを開始します。
これは HTTP の `GET` リクエスト（HTTP/1.1 以降）として始まり、WebSocket 接続へのアップグレードの意図を示す {{httpheader("Upgrade")}} ヘッダーが含まれていることに注意してください。
また、サーバーが WebSocket 接続へのアップグレードを受け入れたことを確認するために `Sec-WebSocket-Accept` の計算に使用される `Sec-WebSocket-Key` も含まれています。

```http
GET /chat HTTP/1.1
Host: example.com:8000
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
```

サーバーからのレスポンスには、リクエストの `Sec-WebSocket-Key` から計算された値を持つ `Sec-WebSocket-Accept` ヘッダーが含まれており、WebSocket 接続へのアップグレードを受け入れたことを確認します。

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

- {{HTTPHeader("Sec-WebSocket-Key")}}
- {{HTTPHeader("Sec-WebSocket-Version")}}
- {{HTTPHeader("Sec-WebSocket-Protocol")}}
- {{HTTPHeader("Sec-WebSocket-Extensions")}}
- [WebSocket ハンドシェイク](/ja/docs/Web/API/WebSockets_API/Writing_WebSocket_servers#websocket_ハンドシェイク)（WebSocket サーバーを書く）
- [HTTP プロトコルアップグレード機構](/ja/docs/Web/HTTP/Guides/Protocol_upgrade_mechanism)

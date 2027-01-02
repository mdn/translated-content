---
title: Max-Forwards ヘッダー
short-title: Max-Forwards
slug: Web/HTTP/Reference/Headers/Max-Forwards
l10n:
  sourceCommit: 77b4195dec3174497169d2e2de35e1eae29139f0
---

HTTP の **`Max-Forwards`** {{Glossary("request header", "リクエストヘッダー")}}は、{{HTTPMethod("TRACE")}} および {{HTTPMethod("OPTIONS")}} メソッドとともに使用され、リクエストが経由するノード（通常は{{Glossary("Proxy_server", "プロキシー")}})の数を制限します。

その値は、経由しなければならないノードの*最大数*を示す整数です。
各ノードで値がデクリメントされ、宛先に到達するか、受け取った `Max-Forwards` の値が 0 になるまで、リクエストは次のノードへ転送されます。
その後、リクエストは（必要に応じて機密性の高いヘッダーを除いて）{{HTTPStatus("200")}} レスポンスの本文として送り返されます。
これにより、クライアントはテストや診断の目的で、リクエストチェーンの反対側で何が受信されているかを確認できます（特に {{HTTPHeader("Via")}} ヘッダーが重要です）。

`TRACE` または `OPTIONS` リクエストに `Max-Forwards` ヘッダーがない場合、ノードは転送回数の上限がないものとみなします。

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">ヘッダー種別</th>
      <td>{{Glossary("Request header", "リクエストヘッダー")}}</td>
    </tr>
    <tr>
      <th scope="row">{{Glossary("Forbidden request header", "禁止リクエストヘッダー")}}</th>
      <td>いいえ</td>
    </tr>
  </tbody>
</table>

## 構文

```http
Max-Forwards: <integer>
```

## 例

```http
Max-Forwards: 0
Max-Forwards: 10
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

この機能はブラウザー向けのものではなく、ブラウザーにも実装されていません。

## 関連情報

- {{HTTPMethod("TRACE")}} メソッド
- {{HTTPMethod("OPTIONS")}} メソッド
- {{HTTPStatus("405", "405 Method Not Allowed")}}

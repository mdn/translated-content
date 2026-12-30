---
title: Alt-Used ヘッダー
short-title: Alt-Used
slug: Web/HTTP/Reference/Headers/Alt-Used
l10n:
  sourceCommit: ad5b5e31f81795d692e66dadb7818ba8b220ad15
---

HTTP の **`Alt-Used`** {{Glossary("request header", "リクエストヘッダー")}}は、使用中の代替サービスを特定するために使われます。これは、{{HTTPHeader("Host")}} HTTP ヘッダーフィールドがオリジンのホストとポートを特定するのと同様です。

このヘッダーは、代替サービスがループを検出したり、負荷分散のためにトラフィックを区別したり、一般にトラフィックの意図した宛先を特定できるようにしたりすることを意図しています。プロトコルが使われ始めた後でこの情報を導入すると問題になることが分かっているためです。

クライアントがリクエストに代替サービスを使う場合、`Alt-Used` HTTP ヘッダーを使って、サーバーにそのことを示すことができます。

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
Alt-Used: <host>:<port>
```

## ディレクティブ

- `<host>`
  - : サーバーのドメイン名。
- `<port>` {{optional_inline}}
  - : サーバーが待受けしている TCP のポート番号。

## 例

```http
Alt-Used: alternate.example.net
```

## 仕様書

{{Specifications}}

## 関連情報

- {{HTTPHeader("Alt-Svc")}}
- {{HTTPHeader("Host")}}

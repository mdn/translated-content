---
title: Preference-Applied ヘッダー
short-title: Preference-Applied
slug: Web/HTTP/Reference/Headers/Preference-Applied
l10n:
  sourceCommit: 87ca9db1ebe56eb20c1f20b91fca43955d8f0e26
---

HTTP の **`Preference-Applied`** ヘッダーは、{{HTTPHeader("Prefer")}} リクエストヘッダーで指定された優先設定のうち、どれがサーバーによって適用されたかをクライアントに知らせます。

サーバーは、適用されたかどうかがクライアントにとって曖昧になる場合に、優先設定がレスポンスに適用されたことを示します。

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">ヘッダー種別</th>
      <td>
        {{Glossary("Response header", "レスポンスヘッダー")}}
      </td>
    </tr>
    <tr>
      <th scope="row">{{Glossary("Forbidden request header", "禁止リクエストヘッダー")}}</th>
      <td>いいえ</td>
    </tr>
    <tr>
      <th scope="row">
        {{Glossary("CORS-safelisted response header", "CORS セーフリストレスポンスヘッダー")}}
      </th>
      <td>いいえ</td>
    </tr>
  </tbody>
</table>

## 構文

```http
Preference-Applied: <preference>
```

## 例

### サーバーがタイムゾーンの優先設定を適用する

次のリクエストは、イベントを特定のタイムゾーンで表すことをクライアントが希望していることを示しています。

```http
GET /events HTTP/1.1
Host: example.com
Prefer: timezone=America/Los_Angeles
```

サーバーはこの優先設定に対応しており、コンテンツと一緒に `Preference-Applied` ヘッダーを返します。

```http
HTTP/1.1 200 OK
Content-Type: application/json
Preference-Applied: timezone=America/Los_Angeles

[
  {"t": "2023-10-18T05:37:59.611-07:00"},
  {"t": "2023-10-18T07:37:59.611-07:00"},
  {"t": "2023-10-18T09:37:59.611-07:00"}
]
```

## 仕様書

{{Specifications}}

## 関連情報

- {{HTTPHeader("Prefer")}}
- [Prefer ヘッダー](https://docs.oasis-open.org/odata/odata/v4.01/odata-v4.01-part1-protocol.html#_Toc31358871)（docs.oasis-open.org）
- [Prefer ヘッダー](https://docs.postgrest.org/en/v12/references/api/preferences.html)（docs.postgrest.org）

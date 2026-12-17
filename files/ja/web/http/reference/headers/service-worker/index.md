---
title: Service-Worker ヘッダー
short-title: Service-Worker
slug: Web/HTTP/Reference/Headers/Service-Worker
l10n:
  sourceCommit: ad5b5e31f81795d692e66dadb7818ba8b220ad15
---

HTTP の **`Service-Worker`** {{Glossary("request header", "リクエストヘッダー")}}は、サービスワーカーのスクリプトリソースに対するフェッチに含まれます。
このヘッダーは、管理者が監視目的でサービスワーカースクリプトのリクエストを記録するのに役立ちます。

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
Service-Worker: script
```

## ディレクティブ

- `script`
  - : これがスクリプトであることを示す値です。
    このヘッダーで許可されるディレクティブはこれだけです。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{HTTPHeader("Service-Worker-Allowed")}} ヘッダー
- [サービスワーカー API](/ja/docs/Web/API/Service_Worker_API)

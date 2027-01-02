---
title: Service-Worker-Navigation-Preload ヘッダー
short-title: Service-Worker-Navigation-Preload
slug: Web/HTTP/Reference/Headers/Service-Worker-Navigation-Preload
l10n:
  sourceCommit: f0179562ad8e2a4dd1f0916c529792198d7e06b2
---

HTTP の **`Service-Worker-Navigation-Preload`** {{Glossary("request header", "リクエストヘッダー")}}は、そのリクエストが、サービスワーカーのナビゲーションの事前読み込みの間に実行された {{domxref("Window/fetch", "fetch()")}} 操作の結果であることを示します。
これにより、サーバーは通常の `fetch()` とは異なるリソースで応答できます。

このヘッダーを設定することで異なるレスポンスが返される可能性がある場合、サーバーは、異なるレスポンスが別々にキャッシュされるように、レスポンスに {{HTTPHeader("Vary", "Vary: Service-Worker-Navigation-Preload")}} ヘッダーを含めなければなりません。

詳しくは、{{domxref("NavigationPreloadManager.setHeaderValue()")}}（および {{domxref("NavigationPreloadManager")}}）を参照してください。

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
Service-Worker-Navigation-Preload: <value>
```

## ディレクティブ

- `<value>`
  - : 事前読み込みリクエストへのレスポンスで送信すべきデータを示す任意の値です。
    既定値は `true` です。
    サービスワーカーで {{domxref("NavigationPreloadManager.setHeaderValue()")}} を使うことで、他の任意の文字列値に設定できます。

## 例

### サービスワーカーのナビゲーション事前読み込みヘッダー

ナビゲーションの事前読み込みリクエストでは、既定で次のリクエストヘッダーが送信されます。

```http
Service-Worker-Navigation-Preload: true
```

サービスワーカーは、{{domxref("NavigationPreloadManager.setHeaderValue()")}} を使って別のヘッダー値を設定できます。
例えば、リクエストされたリソースの一部を JSON 形式で返すよう求める場合は、値を文字列 `json_fragment1` に設定できます。

```http
Service-Worker-Navigation-Preload: json_fragment1
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [HTTP キャッシュ: Vary](/ja/docs/Web/HTTP/Guides/Caching#vary) と {{HTTPHeader("Vary")}} ヘッダー
- [サービスワーカー API](/ja/docs/Web/API/Service_Worker_API)

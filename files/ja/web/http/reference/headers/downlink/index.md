---
title: Downlink ヘッダー
short-title: Downlink
slug: Web/HTTP/Reference/Headers/Downlink
l10n:
  sourceCommit: ad5b5e31f81795d692e66dadb7818ba8b220ad15
---

{{SeeCompatTable}}

HTTP の **`Downlink`** {{Glossary("request header", "リクエストヘッダー")}}は、[クライアントヒント](/ja/docs/Web/HTTP/Guides/Client_hints)で、クライアントからサーバーへの接続のおおよその帯域幅を Mbps 単位で示すために使用されます。

このヒントにより、サーバーはネットワークの帯域幅に基づいて、送信する情報を選択できます。
例えば、サーバーは帯域幅の小さいネットワークでは、画像やその他のリソースの小さいバージョンを送信することを選択できます。

> [!NOTE]
> {{HTTPHeader("Vary")}} ヘッダーは、ヘッダーの値ごとに異なるリソースが送信されることを示すためにレスポンスで使用されます（[HTTP キャッシュ > Vary](/ja/docs/Web/HTTP/Guides/Caching#vary) を参照）。
> 送信するリソースの決定に `Downlink` を使用する場合でも、{{HTTPHeader("Vary")}} ヘッダーには含めないことを検討してください。頻繁に変わる可能性が高く、実質的にリソースをキャッシュできなくなります。

<table class="properties">
  <tbody>
    <tr>
      <th scope="row">ヘッダー種別</th>
      <td>
        {{Glossary("Request header", "リクエストヘッダー")}},
        <a href="/ja/docs/Web/HTTP/Guides/Client_hints">クライアントヒント</a>
      </td>
    </tr>
    <tr>
      <th scope="row">{{Glossary("Forbidden request header", "禁止リクエストヘッダー")}}</th>
      <td>いいえ</td>
    </tr>
  </tbody>
</table>

## 構文

```http
Downlink: <number>
```

## ディレクティブ

- `<number>`
  - : 下り速度（Mbps 単位）で、最も近い 25 キロビット単位に丸められます。
    下り速度は[フィンガープリンティング](/ja/docs/Glossary/Fingerprinting)の変数として使われる可能性があるため、このヘッダーの値は、悪用の可能性を減らすために意図的に粗くされています。

## 例

サーバーはまず、`Downlink` を含む {{HTTPHeader("Accept-CH")}} レスポンスヘッダーを送信して、`Downlink` ヘッダーを受信することを選択する必要があります。

```http
Accept-CH: Downlink
```

その後、以降のリクエストでクライアントは `Downlink` ヘッダーを返送することがあります。

```http
Downlink: 1.7
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Improving user privacy and developer experience with User-Agent Client Hints](https://developer.chrome.com/docs/privacy-security/user-agent-client-hints) (developer.chrome.com)
- ネットワーククライアントヒント
  - {{HTTPHeader("RTT")}}
  - {{HTTPHeader("ECT")}}
  - {{HTTPHeader("Save-Data")}}
- {{HTTPHeader("Accept-CH")}}
- [HTTP キャッシュ > Vary](/ja/docs/Web/HTTP/Guides/Caching#vary) および {{HTTPHeader("Vary")}}
- {{domxref("NetworkInformation.effectiveType")}}

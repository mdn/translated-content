---
title: RTT ヘッダー
short-title: RTT
slug: Web/HTTP/Reference/Headers/RTT
l10n:
  sourceCommit: ad5b5e31f81795d692e66dadb7818ba8b220ad15
---

{{SeeCompatTable}}

HTTP の **`RTT`** {{Glossary("request header", "リクエストヘッダー")}}は、アプリケーション層でのおおよその往復時間をミリ秒単位で示す[ネットワーククライアントヒント](/ja/docs/Web/HTTP/Guides/Client_hints)です。
RTT ヒントには、トランスポート層の RTT とは異なり、サーバーの処理時間が含まれます。

RTT の値は、[フィンガープリンティング](/ja/docs/Glossary/Fingerprinting)を防ぐため、最も近い 25 ミリ秒単位に丸められます。ただし、攻撃者が同様の往復時間の情報を得るために使える仕組みは他にも多くあります。

このヒントにより、サーバーはネットワークの応答性やレイテンシーに基づいて、送信する情報を選択できます。例えば、送信するリソースを減らすことを選択できます。

> [!NOTE]
> {{HTTPHeader("Vary")}} ヘッダーは、ヘッダーの値ごとに異なるリソースが送信されることを示すためにレスポンスで使用されます（[HTTP キャッシュ > Vary](/ja/docs/Web/HTTP/Guides/Caching#vary) を参照）。送信するリソースの決定に `RTT` を使用する場合でも、{{HTTPHeader("Vary")}} ヘッダーには含めないことを検討してください。頻繁に変わる可能性が高く、実質的にリソースをキャッシュできなくなります。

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
RTT: <number>
```

## ディレクティブ

- `<number>`
  - : おおよその往復時間（ミリ秒単位）で、最も近い 25 ミリ秒単位に丸められます。

## 例

### RTT クライアントヒントの使用

サーバーはまず、`RTT` を含む {{HTTPHeader("Accept-CH")}} レスポンスヘッダーを送信して、`RTT` ヘッダーを受信することを選択する必要があります。

```http
Accept-CH: RTT
```

その後、以降のリクエストでクライアントは `RTT` ヘッダーを返送することがあります。

```http
RTT: 125
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{HTTPHeader("Downlink")}}, {{HTTPHeader("ECT")}}, {{HTTPHeader("Save-Data")}} ネットワーククライアントヒント
- {{HTTPHeader("Accept-CH")}}
- [HTTP キャッシュ > Vary](/ja/docs/Web/HTTP/Guides/Caching#vary) および {{HTTPHeader("Vary")}}
- {{domxref("NetworkInformation.effectiveType")}}
- [Improving user privacy and developer experience with User-Agent Client Hints](https://developer.chrome.com/docs/privacy-security/user-agent-client-hints) (developer.chrome.com)

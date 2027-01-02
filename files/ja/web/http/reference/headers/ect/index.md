---
title: ECT ヘッダー
short-title: ECT
slug: Web/HTTP/Reference/Headers/ECT
l10n:
  sourceCommit: 87adaa5384b1015690f3435ce0ba64ac097764eb
---

{{SeeCompatTable}}

HTTP の **`ECT`** {{Glossary("request header", "リクエストヘッダー")}}は、[クライアントヒント](/ja/docs/Web/HTTP/Guides/Client_hints)で{{Glossary("effective connection type", "有効接続種別")}}を示すために使用されます。値は `slow-2g`、`2g`、`3g`、`4g` のいずれかです。

この値は、データ転送に実際に使用される仕組みではなく、接続の待ち時間と帯域幅に最も近い「ネットワークプロファイル」を表します。
例えば、`2g` は待ち時間が長く帯域幅が狭い低速の Wi-Fi 接続を表すために使用される場合があります。一方、`4g` は高速な光ファイバーのブロードバンドネットワークを表す場合があります。

このヒントにより、サーバーはネットワークの大まかな特性に基づいて送信する情報を選択できます。例えば、サーバーは能力の低い接続では、画像やその他のリソースの小さい版を送信することを選択できます。この値は、送信する情報を決定するための開始点として使用される場合もあり、さらに {{HTTPHeader("RTT")}} ヒントと {{HTTPHeader("Downlink")}} ヒントの情報を使用して絞り込むことができます。

> [!NOTE]
> サーバーが {{HTTPHeader("Accept-CH")}} で `ECT` を指定する場合、異なる ECT 値ごとにレスポンスをキャッシュする必要があることを示すために、{{HTTPHeader("Vary")}} でも指定することがあります。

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
ECT: <value>
```

## ディレクティブ

- `<value>`
  - : {{Glossary("effective connection type", "有効接続種別")}}を示す値です。`slow-2g`、`2g`、`3g`、`4g` のいずれかになります。

## 例

サーバーは、`ECT` を含む {{HTTPHeader("Accept-CH")}} レスポンスヘッダーを送信して、`ECT` ヘッダーの受信にオプトインする必要があります。

```http
Accept-CH: ECT
```

その後、そのクライアントは後続のリクエストで `ECT` ヘッダーを送信する場合があります。

```http
ECT: 2g
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Improving user privacy and developer experience with User-Agent Client Hints](https://developer.chrome.com/docs/privacy-security/user-agent-client-hints)<sup>(英語)</sup>
- ネットワーククライアントヒント
  - {{HTTPHeader("Downlink")}}
  - {{HTTPHeader("RTT")}}
  - {{HTTPHeader("Save-Data")}}

- {{HTTPHeader("Accept-CH")}}
- [HTTP キャッシュ > Vary](/ja/docs/Web/HTTP/Guides/Caching#vary) および {{HTTPHeader("Vary")}}
- {{domxref("NetworkInformation.effectiveType")}}

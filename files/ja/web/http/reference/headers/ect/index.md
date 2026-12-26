---
title: ECT ヘッダー
short-title: ECT
slug: Web/HTTP/Reference/Headers/ECT
l10n:
  sourceCommit: 87adaa5384b1015690f3435ce0ba64ac097764eb
---

{{SeeCompatTable}}

HTTP の **`ECT`** {{Glossary("request header", "リクエストヘッダー")}}は、[クライアントヒント](/ja/docs/Web/HTTP/Guides/Client_hints)で{{Glossary("effective connection type", "有効接続種別")}}を示すために使用されます。値は `slow-2g`、`2g`、`3g`、`4g` のいずれかです。

この値は、データ転送に実際に使用される仕組みではなく、接続のレイテンシーと帯域幅に最もよく一致する「ネットワークプロファイル」を表します。
例えば、`2g` はレイテンシーが高く帯域幅が小さい遅い Wi-Fi 接続を表すために使用されることがあり、`4g` は高速な光ファイバーブロードバンドネットワークを表すことがあります。

このヒントにより、サーバーはネットワークの大まかな特性に基づいて、送信する情報を選択できます。例えば、サーバーは性能の低い接続では小さいバージョンの画像やその他のリソースを送信することを選択できます。この値は、送信する情報を判断するための出発点として使用することもでき、{{HTTPHeader("RTT")}} および {{HTTPHeader("Downlink")}} ヒントの情報を使用してさらに絞り込むことができます。

> [!NOTE]
> {{HTTPHeader("Accept-CH")}} で `ECT` を指定するサーバーは、異なる ECT 値ごとにレスポンスをキャッシュすべきことを示すために、{{HTTPHeader("Vary")}} でもそれを指定することがあります。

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
  - : {{Glossary("effective connection type", "有効接続種別")}}を示す値。`slow-2g`、`2g`、`3g`、`4g` のいずれかです。

## 例

サーバーはまず、`ECT` を含む {{HTTPHeader("Accept-CH")}} レスポンスヘッダーを送信して、`ECT` ヘッダーを受信することを選択する必要があります。

```http
Accept-CH: ECT
```

その後、以降のリクエストでクライアントは `ECT` ヘッダーを返送することがあります。

```http
ECT: 2g
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Improving user privacy and developer experience with User-Agent Client Hints](https://developer.chrome.com/docs/privacy-security/user-agent-client-hints) (developer.chrome.com)
- ネットワーククライアントヒント
  - {{HTTPHeader("Downlink")}}
  - {{HTTPHeader("RTT")}}
  - {{HTTPHeader("Save-Data")}}

- {{HTTPHeader("Accept-CH")}}
- [HTTP キャッシュ > Vary](/ja/docs/Web/HTTP/Guides/Caching#vary) および {{HTTPHeader("Vary")}}
- {{domxref("NetworkInformation.effectiveType")}}

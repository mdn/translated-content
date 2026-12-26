---
title: Effective connection type (有効接続種別)
slug: Glossary/Effective_connection_type
l10n:
  sourceCommit: 2547f622337d6cbf8c3794776b17ed377d6aad57
---

**有効接続種別** (ECT) とは、実際のネットワーク接続がテザリングによるブロードバンド接続や Wi-Fi 接続であっても、測定されたネットワーク性能に基づいて、3G などの携帯回線の接続種別を示すものです。

観測されたラウンドトリップタイムと下り速度の値に基づいて、`slow-2g`、`2g`、`3g`、`4g` の値が決まります。

| ECT       | 最小 {{glossary("Round Trip Time", "RTT")}} | 最大下り速度 | 説明                                                                  |
| --------- | ------------------------------------------- | ------------ | --------------------------------------------------------------------- |
| `slow-2g` | 2000ms                                      | 50Kbps       | テキストのみのページなど、少量のデータ転送にのみ適しています。        |
| `2g`      | 1400ms                                      | 70Kbps       | 小さな画像の転送に適しています。                                      |
| `3g`      | 270ms                                       | 700Kbps      | 高解像度の画像、音声、SD 動画など、大容量のデータ転送に適しています。 |
| `4g`      | 0ms                                         | ∞            | HD 動画やリアルタイム動画などに適しています。                         |

[effectiveType](/ja/docs/Web/API/NetworkInformation/effectiveType) は [ネットワーク情報 API](/ja/docs/Web/API/Network_Information_API) のプロパティで、JavaScript からは [navigator.connection](/ja/docs/Web/API/Navigator/connection) オブジェクトを通じて利用できます。有効接続種別を確認するには、対応ブラウザーで開発者ツールのコンソールを開き、次のように入力してください。

```js
navigator.connection.effectiveType;
```

## 関連情報

- [ネットワーク情報 API](/ja/docs/Web/API/Network_Information_API)
- {{domxref('NetworkInformation')}}
- {{domxref('NetworkInformation.effectiveType')}}
- {{HTTPHeader("ECT")}}

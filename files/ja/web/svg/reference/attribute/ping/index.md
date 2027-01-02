---
title: ping
slug: Web/SVG/Reference/Attribute/ping
l10n:
  sourceCommit: 4c62538fb3d6e71c1d8c380b1ff752cdfd545a12
---

{{SeeCompatTable}}

**`ping`** 属性は、空白区切りの URL のリストで指定します。ハイパーリンクをたどったときに、ブラウザーが本文を `PING` とした `POST` リクエストをこれらの URL に送信します。この属性は次の SVG 要素で使用できます。

- {{SVGElement("a")}}

## 例

```html
<svg viewBox="0 0 150 20" xmlns="http://www.w3.org/2000/svg">
  <a
    href="https://example.com"
    ping="https://example.com/ping https://example.net/log">
    <text x="5" y="15">例</text>
  </a>
</svg>
```

{{EmbedLiveSample("例", "300", "100")}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{SVGAttr("href")}}
- {{domxref("SVGAElement.ping")}}

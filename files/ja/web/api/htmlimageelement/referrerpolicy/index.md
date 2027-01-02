---
title: "HTMLImageElement: referrerPolicy プロパティ"
short-title: referrerPolicy
slug: Web/API/HTMLImageElement/referrerPolicy
l10n:
  sourceCommit: 7b9f3c730d1909846f80c70d84ac265d93d82af2
---

{{APIRef("HTML DOM")}}

**`referrerPolicy`** は {{domxref("HTMLImageElement")}} インターフェイスのプロパティで、リソースの取得時に送信するリファラーを定義します。`<img>` 要素の [`referrerpolicy`](/ja/docs/Web/HTML/Reference/Elements/img#referrerpolicy) コンテンツ属性を反映します。

## 値

文字列で、値は `no-referrer`、`no-referrer-when-downgrade`、`origin`、`origin-when-cross-origin`、`same-origin`、`strict-origin`、`strict-origin-when-cross-origin`、`unsafe-url` のいずれかです。それぞれの意味については、HTML の [`<img>`](/ja/docs/Web/HTML/Reference/Elements/img#referrerpolicy) リファレンスを参照してください。

## 例

```js
const img = new Image();
img.src = "img/logo.png";
img.referrerPolicy = "origin";

const div = document.getElementById("divAround");
div.appendChild(img); // オリジンをリファラーとして画像を取得する
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("HTMLAnchorElement.referrerPolicy")}}
- {{domxref("HTMLAreaElement.referrerPolicy")}}
- {{domxref("HTMLIFrameElement.referrerPolicy")}}

---
title: "HTMLImageElement: attributionSrc プロパティ"
short-title: attributionSrc
slug: Web/API/HTMLImageElement/attributionSrc
l10n:
  sourceCommit: 7b9f3c730d1909846f80c70d84ac265d93d82af2
---

{{APIRef("Attribution Reporting API")}}{{securecontext_header}}{{non-standard_header}}

**`attributionSrc`** は {{domxref("HTMLImageElement")}} インターフェイスのプロパティで、ブラウザーに画像リクエストとともに {{httpheader("Attribution-Reporting-Eligible")}} ヘッダーを送信するように指示します。これは、`<img>` 要素の [`attributionsrc`](/ja/docs/Web/HTML/Reference/Elements/img#attributionsrc) コンテンツ属性を反映します。

詳しくは[帰属レポート API](/ja/docs/Web/API/Attribution_Reporting_API) を参照してください。

## 値

空文字列または空白区切りの URL リストである文字列です。この属性の解釈については、HTML の [`<img>`](/ja/docs/Web/HTML/Reference/Elements/img#attributionsrc) リファレンスを参照してください。

## 例

### 空の attributionSrc を設定

```html
<img src="advertising-image.png" />
```

```js
const imgElem = document.querySelector("img");
imgElem.attributionSrc = "";
```

### URL を含む attributionSrc の設定

```html
<img src="advertising-image.png" />
```

```js
// '=' などの特殊文字が正しく構文解析されない可能性があるため、URL を符号化
const encodedUrlA = encodeURIComponent("https://a.example/register-source");
const encodedUrlB = encodeURIComponent("https://b.example/register-source");

const imgElem = document.querySelector("img");
imgElem.attributionSrc = `${encodedUrlA} ${encodedUrlB}`;
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [帰属レポート API](/ja/docs/Web/API/Attribution_Reporting_API)

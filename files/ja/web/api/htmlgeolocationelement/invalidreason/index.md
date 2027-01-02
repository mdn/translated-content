---
title: "HTMLGeolocationElement: invalidReason プロパティ"
short-title: invalidReason
slug: Web/API/HTMLGeolocationElement/invalidReason
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

{{APIRef("Navigation API")}}{{SeeCompatTable}}

**`invalidReason`** は {{domxref("HTMLGeolocationElement")}} インターフェイスの読み取り専用プロパティで、関連付けられた {{htmlelement("geolocation")}} 要素が無効である場合、その理由を表す列挙値を返します。`<geolocation>` 要素が無効である場合（[無効化とブロック](/ja/docs/Web/HTML/Guides/Permission_elements#検証とブロック)を参照）、機能しなくなります。

{{domxref("HTMLGeolocationElement.isValid")}} プロパティを照会することで `<geolocation>` 要素が有効か無効かを確認できます。また、{{domxref("HTMLGeolocationElement.validationstatuschange_event", "validationstatuschange")}} イベントを使用して、`invalidReason` または `isValid` の変化を検出することができます。

## 値

[無効な理由](/ja/docs/Web/HTML/Guides/Permission_elements#無効な理由)を表す列挙値です。要素が有効な場合は空文字列 (`""`) です。

## 例

### ページ内の要素が多すぎることによる無効化

ページに 4 つの `<geolocation>` 要素を記載すると、次のようになります。

```html
<geolocation></geolocation>
<geolocation></geolocation>
<geolocation></geolocation>
<geolocation></geolocation>
```

これらは機能せず、`invalidReason` プロパティは `unsuccessful_registration` を返します。1 ページで許可される `<geolocation>` 要素の最大数は 3 つです。

### 無効な理由を探る

[無効な理由を探る例](https://mdn.github.io/dom-examples/geolocation-element/exploring-invalid-reasons/)（[ソースコード](https://github.com/mdn/dom-examples/tree/main/geolocation-element/exploring-invalid-reasons)）では、`<geolocation>` 要素が無効になるさまざまな状況を確認できます。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{htmlelement("geolocation")}} 要素

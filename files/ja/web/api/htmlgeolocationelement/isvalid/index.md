---
title: "HTMLGeolocationElement: isValid プロパティ"
short-title: isValid
slug: Web/API/HTMLGeolocationElement/isValid
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

{{APIRef("Navigation API")}}{{SeeCompatTable}}

**`isValid`** は {{domxref("HTMLGeolocationElement")}} インターフェイスの読み取り専用プロパティで、関連付けられた {{htmlelement("geolocation")}} 要素が有効であるか無効であるかを示す論理値を返します。`<geolocation>` 要素が無効である場合（[無効化とブロック](/ja/docs/Web/HTML/Guides/Permission_elements#検証とブロック)を参照）、機能しなくなります。

無効である理由は、{{domxref("HTMLGeolocationElement.invalidReason")}} プロパティを通じて返すことができます。

## 値

論理値です。

- `true` の場合、`<geolocation>` 要素は有効かつ機能しており、位置情報のリクエストに使用できることを意味します。
- `false` の場合、`<geolocation>` 要素は無効で機能せず、位置情報のリクエストに使用できません。

デフォルトは `false` です。

## 例

### 基本的な使い方

```html
<geolocation></geolocation>
```

```js
const geo = document.querySelector("geolocation");
console.log(geo.isValid);
// true。`<geolocation>` 要素が有効である場合
```

`isValid` に関するもっと完全な例については {{domxref("HTMLGeolocationElement.invalidReason")}} ページを参照してください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{htmlelement("geolocation")}} 要素

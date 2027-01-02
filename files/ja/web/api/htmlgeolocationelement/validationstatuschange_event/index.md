---
title: "HTMLGeolocationElement: validationstatuschange イベント"
short-title: validationstatuschange
slug: Web/API/HTMLGeolocationElement/validationstatuschange_event
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

{{APIRef("HTML DOM")}}{{SeeCompatTable}}

**`validationstatuschange`** は {{domxref("HTMLGeolocationElement")}} インターフェイスのイベントで、{{htmlelement("geolocation")}} 要素の検証状態が変化するたびに発生します。この変化は、{{domxref("HTMLGeolocationElement.invalidReason", "invalidReason")}} プロパティの変化に反映されます。また、要素が有効または無効になった場合（[無効化とブロック](/ja/docs/Web/HTML/Guides/Permission_elements#検証とブロック)を参照）は、{{domxref("HTMLGeolocationElement.isValid", "isValid")}} プロパティの変化にも反映されます。

## 構文

イベント名を {{domxref("EventTarget/addEventListener", "addEventListener()")}} で使用してください。

```js-nolint
addEventListener("validationstatuschange", (event) => { })
```

インターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#onevent_プロパティの使用)に代入することもできます。

```js-nolint
onvalidationstatuschange = (event) => { }
```

## イベント型

{{domxref("Event")}} です。

## 例

### `validationstatuschange` を使用して無効な理由を報告

[無効な理由を探るデモ](https://mdn.github.io/dom-examples/geolocation-element/exploring-invalid-reasons/)（[ソースコード](https://github.com/mdn/dom-examples/tree/main/geolocation-element/exploring-invalid-reasons)）では、`validationstatuschange` イベントハンドラーを使用して、`<geolocation>` 要素が有効になったことを報告し、また無効になった際は無効な理由を報告します。

```js
geo.addEventListener("validationstatuschange", () => {
  if (geo.isValid) {
    reasonElem.textContent = `<geolocation> は有効です`;
  } else {
    reasonElem.textContent = `無効な理由: ${geo.invalidReason}`;
  }
});
```

有効性の状態が変化するたび、`<geolocation>` 要素が有効かどうかを {{domxref("HTMLGeolocationElement.isValid")}} を使用して調べ、有効の場合、その旨を確認するメッセージを `<p>` 要素のコンテンツテキストに表示します。`<geolocation>` 要素が無効な場合、{{domxref("HTMLGeolocationElement.invalidReason")}} を `<p>` 要素のコンテンツテキストに表示します。

この例の完全な手順を追った解説については、{{domxref("HTMLGeolocationElement")}} のメインページを参照してください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{htmlelement("geolocation")}} 要素

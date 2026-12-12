---
title: "HTMLInstallElement: validationstatuschange イベント"
short-title: validationstatuschange
slug: Web/API/HTMLInstallElement/validationstatuschange_event
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

{{APIRef("HTML DOM")}}{{SeeCompatTable}}

**`validationstatuschange`** は {{domxref("HTMLInstallElement")}} インターフェイスのイベントで、{{htmlelement("install")}} 要素の検証状態が変化するたびに発生します。この変化は、{{domxref("HTMLInstallElement.invalidReason", "invalidReason")}} プロパティの変化に反映されます。また、要素が有効または無効になった場合（[無効化とブロック](/ja/docs/Web/HTML/Guides/Permission_elements#検証とブロック)を参照）は、{{domxref("HTMLInstallElement.isValid", "isValid")}} プロパティの変化にも反映されます。

## 構文

イベント名を {{domxref("EventTarget/addEventListener", "addEventListener()")}} 等のメソッドで使用するか、イベントハンドラープロパティを設定してください。

```js-nolint
addEventListener("validationstatuschange", (event) => { })

onvalidationstatuschange = (event) => { }
```

## イベント型

{{domxref("Event")}} です。

## 例

### 有効性の詳細を報告

次の `<install>` ボタンを考えます。

```html
<install></install>
```

次のように `validationstatuschange` イベントリスナーを追加できます。

```js
const installElem = document.querySelector("install");

installElem.addEventListener("validationstatuschange", (e) => {
  console.log(`isValid: ${installElem.isValid}`);
  if (!installElem.isValid) {
    console.log(`invalidReason: ${installElem.invalidReason}`);
  }
});
```

この方法では、検証状態が変化した際に {{domxref("HTMLInstallElement.isValid", "isValid")}} の値を記録します。無効な場合は、{{domxref("HTMLInstallElement.invalidReason", "invalidReason")}} も記録します。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("HTMLInstallElement.isValid", "isValid")}}
- {{domxref("HTMLInstallElement.invalidReason", "invalidReason")}}
- {{htmlelement("install")}} 要素

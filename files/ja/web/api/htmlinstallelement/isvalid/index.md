---
title: "HTMLInstallElement: isValid プロパティ"
short-title: isValid
slug: Web/API/HTMLInstallElement/isValid
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

{{APIRef("HTML DOM")}}{{SeeCompatTable}}

**`isValid`** は {{domxref("HTMLInstallElement")}} インターフェイスの読み取り専用プロパティで、関連付けられた {{htmlelement("install")}} 要素が有効か無効かを示す論理値です（[無効化とブロック](/ja/docs/Web/HTML/Guides/Permission_elements#検証とブロック)を参照）。`<install>` 要素が無効である場合、機能しなくなります。

無効である理由は、{{domxref("HTMLInstallElement.invalidReason")}} プロパティを確認します。また、{{domxref("HTMLInstallElement.validationstatuschange_event", "validationstatuschange")}} イベントを使用して、`invalidReason` または `isValid` が変化したことを検出できます。

## 値

論理値です。

- `true` の場合、`<install>` 要素は有効であり、[プログレッシブウェブアプリ (PWA)](/ja/docs/Glossary/Progressive_web_apps) のインストールに使用できます。
- `false` の場合、`<install>` 要素は無効であり、PWA のインストールに使用できません。

デフォルトは `false` です。

## 例

### 有効性の詳細を報告

次の `<install>` ボタンがあったとします。￥

```html
<install></install>
```

この要素に {{domxref("HTMLInstallElement.validationstatuschange_event", "validationstatuschange")}} イベントリスナーを次のように追加できます。

```js
const installElem = document.querySelector("install");

installElem.addEventListener("validationstatuschange", (e) => {
  console.log(`isValid: ${installElem.isValid}`);
  if (!installElem.isValid) {
    console.log(`invalidReason: ${installElem.invalidReason}`);
  }
});
```

この方法では、検証状態が変化した際に `isValid` の値を記録します。無効な場合は、{{domxref("HTMLInstallElement.invalidReason", "invalidReason")}} も記録します。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("HTMLInstallElement.invalidReason")}}
- {{domxref("HTMLInstallElement.validationstatuschange_event", "validationstatuschange")}} イベント
- {{htmlelement("install")}} 要素

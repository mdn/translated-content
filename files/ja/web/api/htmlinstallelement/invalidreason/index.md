---
title: "HTMLInstallElement: invalidReason プロパティ"
short-title: invalidReason
slug: Web/API/HTMLInstallElement/invalidReason
l10n:
  sourceCommit: bc2f6d4665ee18bf7d2b6eba69b29a92f7245894
---

{{APIRef("HTML DOM")}}{{SeeCompatTable}}

**`invalidReason`** は {{domxref("HTMLInstallElement")}} インターフェイスの読み取り専用プロパティで、関連付けられた {{htmlelement("install")}} 要素が無効である理由を表す列挙値です（[無効化とブロック](/ja/docs/Web/HTML/Guides/Permission_elements#検証とブロック)を参照）。
要素が無効な場合、機能しなくなります。

{{domxref("HTMLInstallElement.isValid")}} プロパティを照会することで `<install>` 要素が有効か無効かを確認できます。また、{{domxref("HTMLInstallElement.validationstatuschange_event", "validationstatuschange")}} イベントを使用して、`invalidReason` または `isValid` の変化を検出することができます。

## 値

[無効な理由](/ja/docs/Web/HTML/Guides/Permission_elements#無効な理由)を表す列挙値です。要素が有効な場合は空文字列 (`""`) です。

## 例

### コントラストが悪いことによる無効化

PWA 内に次の `<install>` 要素を記載します。

```html
<install class="bad-contrast"></install>
```

次の CSS を使用してスタイルを指定します。

```css
.bad-contrast {
  background-color: red;
  color: orange;
}
```

この `<install>` 要素は PWA をインストールせず、`invalidReason` プロパティは `style_invalid` を返します。次のように記録できます。

```js
const installElem = document.querySelector("install");
console.log(installElem.invalidReason);
```

### `<iframe>` 内での使用による無効化

ページに次の `<install>` 要素を記載します。

```html
<install></install>
```

そのページを PWA 内で `<iframe>` を使用して埋め込むと次のようになります。

```html
<iframe src="install-content.html"></iframe>
```

この `<install>` 要素は PWA をインストールせず、`invalidReason` プロパティは `illegal_subframe` を返します。

### 無効な理由を探る

[無効な理由を探る例](https://mdn.github.io/pwa-examples/install-demos/exploring-invalid-reasons/)（[ソースコード](https://github.com/mdn/pwa-examples/tree/main/install-demos/exploring-invalid-reasons)）では、`<install>` 要素が無効になるさまざまな状況を確認できます。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("HTMLInstallElement.isValid")}}
- {{domxref("HTMLInstallElement.validationstatuschange_event", "validationstatuschange")}} イベント
- {{htmlelement("install")}} 要素

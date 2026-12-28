---
title: "HTMLAnchorElement: attributionSourceId プロパティ"
short-title: attributionSourceId
slug: Web/API/HTMLAnchorElement/attributionSourceId
l10n:
  sourceCommit: 44a5fa2aace490e0114349d9d683675b2f5cacce
---

{{APIRef("HTML DOM")}}

**`attributionSourceId`** は {{domxref("HTMLAnchorElement")}} インターフェイスのプロパティで、{{htmlelement("a")}} 要素の `attributionsourceid` 属性を取得および設定します。

`attributionSourceId` は、別のサイトへのリンクをたどる際にクリックされたコンテンツを識別するため、[プライベートクリック測定](https://privacycg.github.io/private-click-measurement/)仕様の一部として使用されます。

## 値

数値です。プライベートクリック測定で有効な値は `0` ～ `255` です。デフォルト値は `0` です。この範囲外の値を設定してもエラーにはなりませんが、帰属目的にはブラウザーから無視されます。

## 例

### リンクに帰属ソース ID を設定

```html
<a
  id="ad-link"
  href="https://example.com"
  attributiondestination="https://example.com">
  当店を訪問
</a>
```

```js
const adLink = document.getElementById("ad-link");
adLink.attributionSourceId = 17;

console.log(adLink.attributionSourceId); // 17
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("HTMLAnchorElement")}}
- {{htmlelement("a")}} HTML 要素
- [プライベートクリック測定](https://privacycg.github.io/private-click-measurement/)仕様

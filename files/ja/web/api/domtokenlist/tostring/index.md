---
title: "DOMTokenList: toString() メソッド"
short-title: toString()
slug: Web/API/DOMTokenList/toString
l10n:
  sourceCommit: 494edeb208c312a26b7f5efb0902799d89a2bb33
---

{{APIRef("DOM")}}

**`toString()`** は、{{domxref("DOMTokenList")}} インターフェイスの{{Glossary("stringifier", "文字列化")}}メソッドで、トークンリストの値を文字列にシリアライズして返します。返値は、空白で区切られたトークンのリストで、{{domxref("DOMTokenList.value")}} プロパティと等しいです。

## Syntax

```js-nolint
toString()
```

### 引数

なし。

### 返値

文字列です。

## 例

```js
const element = document.createElement("div");
const classes = element.classList;

element.className = "shop empty-cart";
classes.add("logged-in", "dark-mode");

console.log(classes.toString());
// "shop empty-cart logged-in dark-mode"
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("Element.classList")}}
- {{domxref("DOMTokenList.add()")}}

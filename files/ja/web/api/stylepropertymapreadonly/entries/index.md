---
title: "StylePropertyMapReadOnly: entries() メソッド"
short-title: entries()
slug: Web/API/StylePropertyMapReadOnly/entries
l10n:
  sourceCommit: 285179734bb0505a755c76aa556b6cb12d81b643
---

{{APIRef("CSS Typed Object Model API")}} {{AvailableInWorkers}}

**`StylePropertyMapReadOnly.entries()`** メソッドは、このオブジェクトが持つ列挙可能なプロパティの `[key, value]` の組の配列を、 {{jsxref("Statements/for...in", "for...in")}} ループで提供されるのと同じ順序で返します（違いは for-in ループではプロトタイプチェーン内のプロパティも列挙する点です）。

## 構文

```js-nolint
entries()
```

### 引数

なし。

### 返値

この `StylePropertyMapReadOnly` オブジェクトが持つ列挙可能な `[key, value]` の組の配列です。

## 例

### 基本的な使い方

以下のコードは、要素の計算済みスタイルに対して `StylePropertyMapReadOnly.entries()` メソッドを使用する例です。

```js
// DOM 要素を取得
const buttonEl = document.querySelector("button");

// computedStyleMap() ですべての計算済みスタイルを取得
const allComputedStyles = buttonEl.computedStyleMap();

// entries は項目の反復可能オブジェクトを返します
const iterableStyles = allComputedStyles.entries();

// 最初の項目を align-content、2 番目の項目を CSSStyleValue とする 2 項目の配列を返します
console.log(iterableStyles.next().value);
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

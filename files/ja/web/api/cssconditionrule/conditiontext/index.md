---
title: "CSSConditionRule: conditionText プロパティ"
short-title: conditionText
slug: Web/API/CSSConditionRule/conditionText
l10n:
  sourceCommit: 63cbf204323f117a2a80c7aa6273e50253ab9d07
---

{{ APIRef("CSSOM") }}

**`conditionText`** は {{domxref("CSSConditionRule")}} インターフェイスの読み取り専用プロパティで、この CSS ルールのテキストを返します。

## 値

文字列です。

## 例

次の例では、{{domxref("CSSMediaRule")}} で `conditionText` の値を読み取ります。これは{{domxref("CSSConditionRule")}} インターフェイスを実装しています。

```css
@media (width >= 500px) {
  body {
    color: blue;
  }
}
```

```js
const targetRule = document.styleSheets[0].cssRules[0];
console.log(targetRule.conditionText); // "(width >= 500px)"
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [動的なスタイル情報の使用](/ja/docs/Web/API/CSS_Object_Model/Using_dynamic_styling_information)

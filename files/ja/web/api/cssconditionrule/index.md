---
title: CSSConditionRule
slug: Web/API/CSSConditionRule
l10n:
  sourceCommit: 85fccefc8066bd49af4ddafc12c77f35265c7e2d
---

{{ APIRef("CSSOM") }}

**`CSSConditionRule`** インターフェイスを実装するオブジェクトは、条件と文のブロックからなる単一の条件付き CSS [アットルール](/ja/docs/Web/CSS/Guides/Syntax/At-rules)を表します。

`CSSConditionRule` からは、{{domxref("CSSMediaRule")}}、{{domxref("CSSContainerRule")}}、{{domxref("CSSSupportsRule")}} の 3 つのオブジェクトが派生しています。

{{InheritanceDiagram}}

## インスタンスプロパティ

_祖先である {{domxref("CSSGroupingRule")}} および {{domxref("CSSRule")}} から継承したプロパティがあります。_

- {{domxref("CSSConditionRule.conditionText")}} {{ReadOnlyInline}}
  - : ルールの条件となるテキストを表します。

## インスタンスメソッド

_祖先である {{domxref("CSSGroupingRule")}} および {{domxref("CSSRule")}} から継承したメソッドがあります。_

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [動的なスタイル情報の使用](/ja/docs/Web/API/CSS_Object_Model/Using_dynamic_styling_information)

---
title: "SVGAnimatedString: baseVal プロパティ"
short-title: baseVal
slug: Web/API/SVGAnimatedString/baseVal
l10n:
  sourceCommit: 41a472e5bad6c6d2698d6e85c1172909cb102fa1
---

{{APIRef("SVG")}}

> [!WARNING]
> `baseVal` プロパティは、反映された属性のアニメーションされていない値を設定するために使用できます。
> {{domxref("SVGScriptElement/href","SVGScriptElement.href.baseVal")}} の場合、このプロパティは SVG スクリプト要素に読み込まれる外部スクリプトの URL を表します。
> このような API は[インジェクションシンク](/ja/docs/Web/API/Trusted_Types_API#概念と使い方)として知られ、[クロスサイトスクリプティング (XSS)](/ja/docs/Web/Security/Attacks/XSS) 攻撃の経路になり得ます。
>
> スクリプトを読み込むことができる場所を制限する[コンテンツセキュリティポリシー (CSP)](/ja/docs/Web/HTTP/Guides/CSP)を設定し、文字列の代わりに常に {{domxref("TrustedScriptURL")}} オブジェクトを代入し、[信頼型を強制する](/ja/docs/Web/API/Trusted_Types_API#csp_を使用した信頼型の強制)ことで、このリスクを軽減できます。
> 詳しくは、{{domxref("SVGScriptElement.href")}} の[セキュリティの注意事項](/ja/docs/Web/API/SVGScriptElement/href#セキュリティの注意事項)を参照してください。

**`baseVal`** は {{domxref("SVGAnimatedString")}} インターフェイスのプロパティで、指定された属性の基底値を取得または設定します。

これは、アニメーションが適用される前の反映された属性の値です。

## 値

プロパティを取得すると、設定されている場合は、反映された属性のアニメーションされていない値を表す文字列が返されます。
反映された属性が指定されておらず、代替となる非推奨のバージョンが設定されている場合は、その値が代わりに返されます。
どちらの反映された属性も設定されていない場合、反映された属性に初期値が存在すればその初期値が返され、存在しなければ空文字列 (`""`) が返されます。

反映された属性の要素が {{domxref("SVGScriptElement")}} であり、かつ [信頼型](/ja/docs/Web/API/Trusted_Types_API)が [CSP によって強制されている](/ja/docs/Web/API/Trusted_Types_API#csp_を使用した信頼型の強制)場合、プロパティには {{domxref("TrustedScriptURL")}} を設定する必要があります。
その他のすべての場合、値には文字列（または文字列に解決できるオブジェクト）を指定できます。
反映された属性が定義されている場合はその値を設定し、反映された属性は定義されておらず代替となる非推奨バージョンが定義されている場合は、その代替バージョンの値を設定します。

{{domxref("TrustedScriptURL")}} またはその他の信頼型は、すべての要素の `baseVal` に設定できます。信頼型は文字列に解決されるためです。
ただし、信頼型が強制されている場合は、{{domxref("SVGScriptElement/href","SVGScriptElement.href.baseVal")}} に {{domxref("TrustedScriptURL")}} を使用しなければなりません。

## 例外

- {{jsxref("TypeError")}}
  - : 反映された属性の要素が {{domxref("SVGScriptElement")}} であり、かつ [信頼型](/ja/docs/Web/API/Trusted_Types_API)が [CSP によって強制されている](/ja/docs/Web/API/Trusted_Types_API#csp_を使用した信頼型の強制)ときに、デフォルトポリシーが定義されていない場合に、プロパティへ文字列を設定すると発生します。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

---
title: "Element: outerHTML プロパティ"
short-title: outerHTML
slug: Web/API/Element/outerHTML
l10n:
  sourceCommit: 41a472e5bad6c6d2698d6e85c1172909cb102fa1
---

{{APIRef("DOM")}}

> [!WARNING]
> このプロパティは入力を HTML として構文解析し、結果を DOM に書き込みます。
> このような API は[インジェクションシンク](/ja/docs/Web/API/Trusted_Types_API#概念と使い方)として知られており、入力が攻撃者からのものである場合、[クロスサイトスクリプティング (XSS)](/ja/docs/Web/Security/Attacks/XSS) 攻撃の経路となる可能性があります。
>
> 文字列の代わりに常に `TrustedHTML` オブジェクトを代入し、[信頼型を強制する](/ja/docs/Web/API/Trusted_Types_API#csp_を使用した信頼型の強制)ことで、このリスクを軽減できます。
> 詳しくは[セキュリティ上の考慮事項](#セキュリティ上の考慮事項)を参照してください。

**`outerHTML`** は {{domxref("Element")}} インターフェイスの属性で、要素とその子孫の HTML または XML マークアップを取得または設定します。どちらの場合も、{{glossary("shadow tree", "シャドウルート")}}は省略されます。

要素の内容を取得または設定する場合は、代わりに {{domxref("Element.innerHTML", "innerHTML")}} プロパティを使用してください。

## 値

プロパティを取得すると、`element` とその子孫をシリアライズした HTML を含む文字列が返されます。

プロパティの設定には、{{domxref("TrustedHTML")}} オブジェクトまたは文字列を指定できます。
入力は HTML として解析され、その要素とすべての子孫を置き換えます。
値を `null` に設定すると、その `null` は空文字列 (`""`) に変換されるため、`element.outerHTML = null` は `element.outerHTML = ""` と等価になります。

### 例外

- `NoModificationAllowedError` {{domxref("DOMException")}}
  - : {{domxref("Document")}} の直接の子である要素、たとえば {{domxref("Document.documentElement")}} に対して `outerHTML` を設定しようとした場合に発生します。
- `SyntaxError` {{domxref("DOMException")}}
  - : 整形式ではない XML 入力を使用して `outerHTML` を設定しようとした場合に発生します。
- {{jsxref("TypeError")}}
  - : [信頼型](/ja/docs/Web/API/Trusted_Types_API)が[CSP によって強制](/ja/docs/Web/API/Trusted_Types_API#csp_を使用した信頼型の強制)され、デフォルトポリシーが定義されていない場合に、プロパティに文字列を設定した場合に発生します。

## 解説

`outerHTML` は要素のシリアライズを取得するか、要素の親内で置き換える HTML または XML を設定します。

要素に親ノードがない場合、`outerHTML` プロパティに値を設定しても要素や子孫は変更されません。

```js
const div = document.createElement("div");
div.outerHTML = '<div class="test">test</div>';
console.log(div.outerHTML); // 出力: "<div></div>"
```

また、要素は文書内で置き換えられますが、`outerHTML` プロパティに値を設定した変数は元の要素への参照を保持します。

```js
const p = document.querySelector("p");
console.log(p.nodeName); // "P"
p.outerHTML = "<div>This div replaced a paragraph.</div>";
console.log(p.nodeName); // "P"
```

### エスケープされた属性値

返される値では、HTML 属性の一部の値がエスケープされます。
以下では `&` 文字がエスケープされています。

```js
const anchor = document.createElement("a");
anchor.href = "https://developer.mozilla.org?a=b&c=d";
console.log(anchor.outerHTML); // "<a href='https://developer.mozilla.org?a=b&amp;c=d'></a>"
```

ブラウザーによっては、属性値に `<` と `>` が含まれる場合、それらを `&lt;` と `&gt;` にシリアライズします（[ブラウザーの互換性](#ブラウザーの互換性)を参照）。
これは、攻撃者が[無害化関数](/ja/docs/Web/Security/Attacks/XSS#無害化)を回避する入力を作成し、クロスサイトスクリプティング (XSS) 攻撃を可能にする潜在的な脆弱性（[mutation XSS](https://securitum.com/mutation-xss-via-mathml-mutation-dompurify-2-0-17-bypass.html)）を防ぐためです。

### Shadow DOM に関する考慮事項

プロパティから読み取った DOMツリーのシリアライズには、{{glossary("shadow tree", "シャドウルート")}}は含まれません。
シャドウルートを含む要素の HTML シリアライズを取得する場合は、代わりに {{domxref("Element.getHTML()")}} メソッドを使用しなければなりません。
なお、これは要素の「内容」を取得します。

同様に、`outerHTML` を使用して要素の内容を設定すると、HTML 入力はシャドウルートを含まない DOM 要素として解析されます。
たとえば、[`<template>`](/ja/docs/Web/HTML/Reference/Elements/template) は、[`shadowrootmode`](/ja/docs/Web/HTML/Reference/Elements/template#shadowrootmode) 属性が指定されているかどうかにかかわらず、{{domxref("HTMLTemplateElement")}}として解析されます。
宣言型シャドウルートを含む HTML 入力から要素の「内容」を設定する場合は、代わりに {{domxref("Element.setHTMLUnsafe()")}} または {{domxref("ShadowRoot.setHTMLUnsafe()")}} を使用しなければなりません。

### セキュリティ上の考慮事項

`outerHTML` プロパティは、ユーザーから提供された潜在的に安全でない文字列を DOM に挿入するために使用される可能性があるため、[クロスサイトスクリプティング (XSS)](/ja/docs/Web/Security/Attacks/XSS) 攻撃の経路になり得ます。
このプロパティは、注入された {{HTMLElement("script")}} 要素が実行されることを防ぎますが、攻撃者が悪意のある JavaScript を実行する HTML を作成するほかの多くの方法には影響を受けます。
たとえば、以下の例では、{{htmlelement("img")}} の `src` 値が有効な画像 URL ではないため、`error` イベントハンドラー内のコードが実行されます。

```js
const name = "<img src='x' onerror='alert(1)'>";
element.outerHTML = name; // alert を表示
```

文字列の代わりに常に {{domxref("TrustedHTML")}} オブジェクトを代入し、[`require-trusted-types-for`](/ja/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/require-trusted-types-for) CSP ディレクティブを使用して[信頼型を強制](/ja/docs/Web/API/Trusted_Types_API#csp_を使用した信頼型の強制)することで、これらの問題を軽減できます。
これにより、入力は変換関数を通過し、挿入前に潜在的に危険なマークアップを除去するための[無害化](/ja/docs/Web/Security/Attacks/XSS#無害化)処理を行う機会が得られます。

## 例

### 要素のシリアライズを取得

`outerHTML` を読み取ると、ユーザーエージェントは要素をシリアライズします。

以下の HTML があるとします。

```html
<div id="example">
  <p>Content</p>
  <p>Further Elaborated</p>
</div>
```

次のようにして、{{htmlelement("div")}} のマークアップを取得して記録できます。

```js
const myElement = document.querySelector("#example");
const contents = myElement.outerHTML;
console.log(contents);
// '<div id="example">\n  <p>Content</p>\n  <p>Further Elaborated</p>\n</div>'
```

### 要素を置き換える

この例では、要素の `outerHTML` プロパティに HTML を代入して、DOM 内の要素を置き換えます。
XSS のリスクを軽減するため、まず HTML を含む文字列から `TrustedHTML` オブジェクトを作成し、そのオブジェクトを `outerHTML` に代入します。

Trusted Types は一部のブラウザーで未対応のため、最初に [Trusted Types tinyfill](/ja/docs/Web/API/Trusted_Types_API#trusted_types_tinyfill) を定義します。
これは Trusted Types JavaScript API の透過的な代替として機能します。

```js
if (typeof trustedTypes === "undefined")
  trustedTypes = { createPolicy: (n, rules) => rules };
```

次に、入力文字列を {{domxref("TrustedHTML")}} インスタンスへ変換する {{domxref("TrustedTypePolicy/createHTML", "createHTML()")}} を定義する {{domxref("TrustedTypePolicy")}} を作成します。
一般的には、`createHTML()` の実装で [DOMPurify](https://github.com/cure53/DOMPurify) などのライブラリーを使用して入力を無害化します。

```js
const policy = trustedTypes.createPolicy("my-policy", {
  createHTML: (input) => DOMPurify.sanitize(input),
});
```

次に、この `policy` オブジェクトを使用して潜在的に安全でない入力文字列から `TrustedHTML` オブジェクトを作成し、その結果を要素に代入します。

```js
// 潜在的に悪意のある文字列
const untrustedString = "<p>I might be XSS</p><img src='x' onerror='alert(1)'>";

// ポリシーを使用して TrustedHTML インスタンスを作成
const trustedHTML = policy.createHTML(untrustedString);

// 信頼された文字列を含む TrustedHTML を注入
const element = document.querySelector("#container");
element.outerHTML = trustedHTML; // id が "container" の要素を置き換える

// #container div は文書ツリーの一部ではなくなる
```

> [!WARNING]
> `outerHTML` に文字列を直接代入することはできますが、挿入する文字列に潜在的に悪意のあるコンテンツが含まれる可能性がある場合、これは[セキュリティリスク](#セキュリティ上の考慮事項)になります。
> コンテンツを挿入前に無害化するために `TrustedHTML` を使用し、[信頼型を強制する](/ja/docs/Web/API/Trusted_Types_API#csp_を使用した信頼型の強制)ための CSP ヘッダーを設定してください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- DOM ツリーを XML 文字列にシリアライズ: {{domxref("XMLSerializer")}}
- XML または HTML を DOM ツリーに解釈: {{domxref("DOMParser")}}
- {{domxref("HTMLElement.outerText")}}

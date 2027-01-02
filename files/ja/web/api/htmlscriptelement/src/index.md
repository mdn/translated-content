---
title: "HTMLScriptElement: src プロパティ"
short-title: src
slug: Web/API/HTMLScriptElement/src
l10n:
  sourceCommit: 41a472e5bad6c6d2698d6e85c1172909cb102fa1
---

{{APIRef("HTML DOM")}}

> [!WARNING]
> このプロパティは、スクリプト要素に読み込む外部スクリプトの URI を表します。スクリプトの {{domxref("HTMLScriptElement/type","type")}}によっては、実行可能になる場合があります。
> このような API は[インジェクションシンク](/ja/docs/Web/API/Trusted_Types_API#概念と使い方)として知られており、[クロスサイトスクリプティング (XSS)](/ja/docs/Web/Security/Attacks/XSS) 攻撃の経路となる可能性があります。
>
> スクリプトの読み込み元を制限する[コンテンツセキュリティポリシー (CSP)](/ja/docs/Web/HTTP/Guides/CSP)を使用し、文字列の代わりに常に {{domxref("TrustedScriptURL")}} オブジェクトを代入して、[信頼型を強制する](/ja/docs/Web/API/Trusted_Types_API#csp_を使用した信頼型の強制)ことで、このリスクを軽減できます。
> 詳しくは[セキュリティ上の考慮事項](#セキュリティ上の考慮事項)を参照してください。

**`src`** は {{domxref("HTMLScriptElement")}} インターフェイスのプロパティで、外部スクリプトの URL を表す文字列です。文書内に直接スクリプトを埋め込む代わりに使用することができます。

これは {{HTMLElement("script")}} 要素の [`src`](/ja/docs/Web/HTML/Reference/Elements/script#src) 属性を反映します。

## 値

プロパティを取得すると、要素のスクリプト URI を含む文字列が返されます。

プロパティの設定には、{{domxref("TrustedScriptURL")}} オブジェクトまたは文字列を指定できます。

### 例外

- {{jsxref("TypeError")}}
  - : [信頼型](/ja/docs/Web/API/Trusted_Types_API)が[CSP によって強制](/ja/docs/Web/API/Trusted_Types_API#csp_を使用した信頼型の強制)され、デフォルトポリシーが定義されていない場合に、プロパティに文字列を設定した場合に発生します。
    モジュールやインポートマップなど、指定された型としてフェッチした URL を解析できない場合にも発生します。

## 解説

**`src`** プロパティは外部スクリプトの URL を表します。
設定されている場合、テキストプロパティ {{domxref("HTMLScriptElement.text","text")}}、{{domxref("HTMLScriptElement.textContent","textContent")}}、{{domxref("HTMLScriptElement.innerText","innerText")}} を介して提供されたスクリプトは無視されます。

### セキュリティの注意事項

`src` プロパティは外部スクリプトの読み込みと実行に使用されます。
フェッチされたスクリプトは現在のページのコンテキストで実行されるため、（URL が自分のサイトとオリジンをまたぐ場合でも）自分のウェブサイトのコードができることはすべて実行できます。
入力がユーザーから提供される場合、これは[クロスサイトスクリプティング (XSS)](/ja/docs/Web/Security/Attacks/XSS) 攻撃の経路となる可能性があります。

信頼できないオリジンから任意の URL を受け入れて実行することは非常に危険です。
ウェブサイトでは、[`script-src`](/ja/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/script-src) ディレクティブ（または [`default-src`](/ja/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/default-src) で定義されたフォールバック）を持つ[コンテンツセキュリティポリシー (CSP)](/ja/docs/Web/HTTP/Guides/CSP) を使用して、実行可能なスクリプトを制御すべきです。
これにより、スクリプトを現在のオリジン、特定のオリジン集合、特定のファイルに制限できます。

このプロパティを使用し、（[`require-trusted-types-for`](/ja/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/require-trusted-types-for) CSP ディレクティ向けに）[信頼型を強制している](/ja/docs/Web/API/Trusted_Types_API#csp_を使用した信頼型の強制)場合は、文字列ではなく常に {{domxref("TrustedScriptURL")}} オブジェクトを代入する必要があります。
これにより、入力は変換関数を通過し、注入前に URL を拒否または変更する機会が得られます。

リソースがウェブサイトから信頼されていても、[サプライチェーン攻撃](/ja/docs/Web/Security/Attacks/Supply_chain_attacks)によって侵害される可能性があります。
この種の攻撃を軽減するには、[サブリソース完全性](/ja/docs/Web/Security/Attacks/Supply_chain_attacks#サブリソース完全性の使用)機能を使用してください。

## 例

### TrustedScriptURL の使用

XSS のリスクを軽減するため、`src` プロパティには常に `TrustedScriptURL` インスタンスを代入すべきです。
また、他の理由で信頼型を強制しており、（CSP の `script-src` によって）許可されたスクリプトソースを使用できるようにする場合にも、これを行う必要があります。

Trusted Types は一部のブラウザーで未対応のため、最初に [Trusted Types tinyfill](/ja/docs/Web/API/Trusted_Types_API#trusted_types_tinyfill) を定義します。
これは、Trusted Types JavaScript API の透過的な代替として機能します。

```js
if (typeof trustedTypes === "undefined")
  trustedTypes = { createPolicy: (n, rules) => rules };
```

次に、入力文字列を {{domxref("TrustedScriptURL")}} インスタンスへ変換する {{domxref("TrustedTypePolicy/createScriptURL", "createScriptURL()")}} メソッドを定義する {{domxref("TrustedTypePolicy")}} を作成します。

この例では、`scriptAllowList` 配列に定義された URL の集合を許可し、それ以外のスクリプトを記録するものとします。

```js
const scriptAllowList = [
  // 許可する URL のリスト
];
const policy = trustedTypes.createPolicy("script-url-policy", {
  createScriptURL(input) {
    if (scriptAllowList.includes(input)) {
      return input; // スクリプトを許可
    }
    console.log(`スクリプトが scriptAllowList にありません: ${input}`);
    return ""; // スクリプトをブロック
  },
});
```

次に、値を代入するスクリプト要素を作成し、その要素への参照を取得します。

```html
<script id="el"></script>
```

```js
// コードを注入するスクリプト要素を取得
const el = document.getElementById("el");
```

次に、`policy` オブジェクトを使用して潜在的に安全でない入力文字列から `trustedScriptURL` インスタンスを作成し、その結果を要素に代入します。

```js
// 潜在的に悪意のある文字列
// untrustedScriptURL は scriptAllowList 配列に含めません
const untrustedScriptURL = "https://evil.example.com/naughty.js";

// ポリシーを使用して TrustedScriptURL インスタンスを作成
const trustedScriptURL = policy.createScriptURL(untrustedScriptURL);

// 信頼された URL を含む TrustedScriptURL を注入
el.src = trustedScriptURL;
```

### `src` プロパティの読み取り

以下の 2 つのスクリプト要素について、ページ URL が `https://example.com` と想定し、`src` プロパティを読み取る方法を示します。

```html
<script id="script-with-src" type="module" src="/main.js"></script>
<script id="script-without-src" type="module"></script>
```

コードはそれぞれのスクリプト要素を読み取り、`src` プロパティの出力を記録します。

```js
const scriptWithSrc = document.getElementById("script-with-src");
console.log(scriptWithSrc.src); // 出力: "https://example.com/main.js"
const scriptWithoutSrc = document.getElementById("script-without-src");
console.log(scriptWithoutSrc.src); // 出力: ""
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

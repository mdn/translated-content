---
title: "ShadowRoot: setHTMLUnsafe() メソッド"
short-title: setHTMLUnsafe()
slug: Web/API/ShadowRoot/setHTMLUnsafe
l10n:
  sourceCommit: 58d3bad21ea0eb40b041258dd92f3b14351594c5
---

{{APIRef("Shadow DOM")}}

> [!WARNING]
> このメソッドは、入力を HTML として構文解析し、その結果を DOM に書き込みます。
> このような API は[インジェクションシンク](/ja/docs/Web/API/Trusted_Types_API#概念と使い方)と呼ばれ、入力が攻撃者から来たものであれば、[クロスサイトスクリプティング (XSS)](/ja/docs/Web/Security/Attacks/XSS) 攻撃の経路となる可能性があります。
>
> このリスクを軽減するには、文字列の代わりに常に `TrustedHTML` オブジェクトを渡し、[信頼型を強制する](/ja/docs/Web/API/Trusted_Types_API#csp_を使用した信頼型の強制)ようにしてください。
> 詳しくは、[無害化メソッドの説明](/ja/docs/Web/API/HTML_Sanitizer_API#無害化メソッド)を参照してください。

> [!NOTE]
> 対応しているブラウザーでは、このメソッドの代わりに、{{domxref("ShadowRoot.setHTML()")}} をほぼ常に使用すべきです。これは、常に [XSS に安全](/ja/docs/Web/API/HTML_Sanitizer_API#xss_対策済みメソッド)だからです。

**`setHTMLUnsafe()`** は {{domxref("ShadowRoot")}} インターフェイスのメソッドで、HTML 入力を {{domxref("DocumentFragment")}} へ構文解析し、必要に応じて不要な要素や属性を除外した上で、それを用いてシャドウ DOM 内の既存のツリーを置き換えることができます。

## 構文

```js-nolint
setHTMLUnsafe(input)
setHTMLUnsafe(input, options)
```

### 引数

- `input`
  - : {{domxref("TrustedHTML")}} のインスタンス、または構文解析の対象となる HTML を定義する文字列。
- `options` {{optional_inline}}
  - : 以下のオプション引数をつけているオプションオブジェクト。
    - `sanitizer` {{optional_inline}}
      - : {{domxref("Sanitizer")}} または {{domxref("SanitizerConfig")}} オブジェクトで、入力のどの要素、属性、コメント、処理指示が許可されたり削除されたりするかを定義します。
        値が `"default"` の文字列を指定することもでき、これは `Sanitizer` を（XSS 対策済みの）[デフォルトのサニタイザー設定](/ja/docs/Web/API/HTML_Sanitizer_API/Default_sanitizer_configuration)を適用します。
        指定しなかった場合、サニタイザーは使用されません。

        なお、同じ設定を複数回使用する場合は、`Sanitizer` を使用し、必要に応じてそれを変更する方が効率的であると考えられます。
    - `runScripts` {{optional_inline}} {{experimental_inline}}
      - : 新しく挿入された HTML に含まれるスクリプトを挿入後に実行するかを示す論理値です。デフォルトは `false` です。

### 返値

なし (`undefined`)。

### 例外

- {{jsxref("TypeError")}}
  - : 以下の場合に例外が発生します。
    - [信頼型](/ja/docs/Web/API/Trusted_Types_API)が [CSP によって強制されている](/ja/docs/Web/API/Trusted_Types_API#csp_を使用した信頼型の強制)場合で、かつデフォルトのポリシーが定義されていないとき、`input` に文字列が渡された。
    - `options.sanitizer` に以下の値が渡された場合。
      - {{domxref("SanitizerConfig")}} が[有効](/ja/docs/Web/API/SanitizerConfig#valid_configuration)ではない。
        例えば、`elements` と `removeElements` の両方の設定項目を含む構成などです。
      - 文字列の値が `"default"` でない場合。
      - {{domxref("Sanitizer")}}、{{domxref("SanitizerConfig")}}、文字列のいずれでもない値。
    - `options.runScripts` が `true`、または信頼型が強制されておりデフォルトポリシーで `createParserOptions` が定義されていないときに `options.sanitizer` が指定された場合です。入力が `TrustedHTML` であっても例外です（オプションとして `TrustedHTMLParserOptions` を渡すと回避できます）。

## 解説

**`setHTMLUnsafe()`** メソッドを使用すると、HTML 文字列を構文解析し、必要に応じて望ましくない要素や属性を除外した上で、それを用いて既存のシャドウ DOM を置き換えることができます。

{{domxref("ShadowRoot.innerHTML")}} とは異なり、入力に含まれる[宣言的シャドウルート](/ja/docs/Web/HTML/Reference/Elements/template#宣言的シャドウ_dom)は DOM として構文解析されます。
HTML 文字列で、具体的なシャドウホスト内に複数の[宣言的シャドウルート](/ja/docs/Web/HTML/Reference/Elements/template#宣言的シャドウ_dom)が定義されている場合、最初の {{domxref("ShadowRoot")}} のみが生成されます。それ以降の宣言は、そのシャドウルート内の `<template>` 要素として構文解析されます。

### セキュリティの注意事項

メソッド名の接尾辞 "Unsafe" は、（{{domxref("ShadowRoot.setHTML()")}}とは異なり）XSS のリスクがあるすべての HTML 要素や属性の除去を強制しないことを示します。
これは、[無害化メソッドの説明](/ja/docs/Web/API/HTML_Sanitizer_API#無害化メソッド)に詳述されている、追加のセキュリティ上の注意事項を伴います。

## 例

### `setHTMLUnsafe()` を信頼型と共に使用

XSS のリスクを軽減するために、まず HTML を含む文字列から `TrustedHTML` オブジェクトを生成し、そのオブジェクトを `setHTMLUnsafe()` に渡します。
信頼型は現時点ですべてのブラウザーで対応していませんので、[信頼型 tinyfill](/ja/docs/Web/API/Trusted_Types_API#信頼型_tinyfill) を定義します。
これは、信頼型 JavaScript API を透過的に置き換えます。

```js
if (typeof trustedTypes === "undefined")
  trustedTypes = { createPolicy: (n, rules) => rules };
```

次に、入力文字列を {{domxref("TrustedHTML")}} インスタンスに変換するための {{domxref("TrustedTypePolicy/createHTML", "createHTML()")}} を定義する {{domxref("TrustedTypePolicy")}} を作成します。
一般的に、`createHTML()` の実装では、下記に示すように、[DOMPurify](https://github.com/cure53/DOMPurify) などのライブラリーを使用して入力を無害化します。

```js
const policy = trustedTypes.createPolicy("my-policy", {
  createHTML: (input) => DOMPurify.sanitize(input),
});
```

次に、この `policy` オブジェクトを使用して、安全性が保証されていない可能性のある入力文字列から `TrustedHTML` オブジェクトを作成します。

```js
// 安全性が保証されていない可能性のある文字列
const untrustedString = "abc <script>alert(1)<" + "/script> def";
// ポリシーを使用して TrustedHTML インスタンスを作成
const trustedHTML = policy.createHTML(untrustedString);
```

`trustedHTML` が用意できたので、下記コードでは、これを `setHTMLUnsafe()` と組み合わせて使用することができます。
まず、対象とする {{domxref("ShadowRoot")}} を作成します。
これは {{domxref("Element.attachShadow()")}} を使用してプログラム的に生成することもできますが、この例では宣言的にルートを作成します。

```html
<div id="host">
  <template shadowrootmode="open">
    <span>シャドウ DOM 内の span 要素</span>
  </template>
</div>
```

次に、`#host` 要素からシャドウルートのハンドルを取得し、`setHTMLUnsafe()` を呼び出します。
入力は変換関数を経由しているため、このメソッドにはサニタイザーを渡しません。

```js
const shadow = document.querySelector("#host").shadowRoot;
// サニタイザーなしで setHTMLUnsafe() を呼び出す（フィルタリングなし）
shadow.setHTMLUnsafe(trustedHTML);
```

### `setHTMLUnsafe()` を信頼型なしで使用

この例では、信頼型を使用していない場合を示しているため、サニタイザーの引数を渡すことになります。

このコードでは、まず信頼できない文字列を生成し、メソッドにサニタイザーを渡すためのいくつかの方法を表示させます。

```js
// 安全性が保証されていない可能性のある文字列
const untrustedString = "abc <script>alert(1)<" + "/script> def";

// シャドウルート要素を取得
const shadow = document.querySelector("#host").shadowRoot;

// 独自のサニタイザーを定義し、setHTMLUnsafe() で使用
// 設定を許可する要素は div、p、button、script のみ
const sanitizer1 = new Sanitizer({
  elements: ["div", "p", "button", "script"],
});
shadow.setHTMLUnsafe(untrustedString, { sanitizer: sanitizer1 });

// setHTMLUnsafe() 内で独自の SanitizerConfig を定義
// <script> 要素を除去するが、その他の安全でない要素や属性は許可する
shadow.setHTMLUnsafe(untrustedString, {
  sanitizer: { removeElements: ["script"] },
});
```

### `setHTMLUnsafe()` ライブサンプル

この例では、さまざまなサニタイザーを使用してこのメソッドを呼び出した場合の動作を「ライブ」デモで示しています。
このコードでは、クリックすると HTML 文字列を挿入できるボタンが定義されています。
1つ目のボタンは、まったく無害化せずに HTML を挿入し、2つ目のボタンは、`<script>` 要素は許可するが、その他の安全でない要素は許可しない独自のサニタイザーを使用します。
元の文字列と挿入された HTML がログに出力されるため、それぞれの場合の結果を確認することができます。

> [!NOTE]
> サニタイザー引数の使い方を示すため、以下のコードでは信頼型ではなく文字列を挿入しています。
> 本番環境のコードでは、このような処理を行わないのが最適です。

#### HTML

HTML は、サニタイザーを使用しない場合と独自のサニタイザーを使用する場合（それぞれ）にHTML を挿入するための 2 つの{{htmlelement("button")}} 要素、例をリセットするための別のボタン、および宣言的シャドウルートを格納する{{htmlelement("div")}} を定義しています。

```html
<button id="buttonNoSanitizer" type="button">なし</button>
<button id="buttonAllowScript" type="button">allowScript</button>
<button id="reload" type="button">再読み込み</button>

<div id="host">
  <template shadowrootmode="open">
    <span>これはシャドウ DOM の中にあります</span>
  </template>
</div>
```

```html hidden
<pre id="log"></pre>
```

```css hidden
#log {
  height: 320px;
  overflow: scroll;
  padding: 0.5rem;
  border: 1px solid black;
  margin: 5px;
}
```

#### JavaScript

```js hidden
const logElement = document.querySelector("#log");
function log(text) {
  logElement.textContent += text;
}
```

```js hidden
if ("Sanitizer" in window) {
```

まず、再読み込みボタン用のハンドラーを定義します。

```js
const reload = document.querySelector("#reload");
reload.addEventListener("click", () => document.location.reload());
```

次に、シャドウルートに注入する入力文字列を定義します。これはすべての場合で同じになります。
これには、{{htmlelement("script")}} 要素と `onclick` ハンドラーが含まれており、どちらも XSS に対して安全ではないと考えられます。
また、シャドウルートへのハンドルとなる変数 `shadow` も取得します。

```js
// 安全でない HTML 文字列を定義
const unsanitizedString = `
  <div>
    <p>シャドウ DOM 内に挿入する段落。
      <button onclick="alert('ボタンがクリックされました！')">ここをクリック</button>
    </p>
    <script src="path/to/a/module.js" type="module"><\/script>
    <p data-id="123"><code>data-</code> 属性を持つ段落</p>
  </div>
`;

const shadow = document.querySelector("#host").shadowRoot;
```

次に、サニタイザーを渡さずに `setHTMLUnsafe()` を使用してシャドウルートを設定するボタンのクリックハンドラーを定義します。
サニタイザーがないため、注入される HTML は入力文字列と一致することが期待されます。

```js
const buttonNoSanitizer = document.querySelector("#buttonNoSanitizer");
buttonNoSanitizer.addEventListener("click", () => {
  // サニタイザーなしで要素のコンテンツを設定
  shadow.setHTMLUnsafe(unsanitizedString);

  // 無害化前と挿入後の HTML をログ出力
  logElement.textContent = "サニタイザーなし\n\n";
  log(`\n無害化前: ${unsanitizedString}`);
  log(`\n\n無害化後: ${shadow.innerHTML}`);
});
```

次のクリックハンドラーは、{{htmlelement("div")}}、{{htmlelement("p")}}、および{{htmlelement("script")}} の各要素のみを許可する独自のサニタイザーを使用して、対象 HTML を設定します。

```js
const allowScriptButton = document.querySelector("#buttonAllowScript");
allowScriptButton.addEventListener("click", () => {
  // 独自のサニタイザーを使用して要素のコンテンツを設定
  const sanitizer1 = new Sanitizer({
    elements: ["div", "p", "script"],
  });
  shadow.setHTMLUnsafe(unsanitizedString, { sanitizer: sanitizer1 });

  // 無害化前と挿入後の HTML をログ出力
  logElement.textContent = "サニタイザー: {elements: ['div', 'p', 'script']}\n";
  log(`\n\n無害化前: ${unsanitizedString}`);
  log(`\n無害化後: ${shadow.innerHTML}`);
});
```

```js hidden
} else {
  log("このブラウザーは HTML 無害化 API に対応していません。");
  // フォールバックまたは代替動作を指定
}
```

#### 結果

「なし」ボタンと「allowScript」ボタンをクリックすると、それぞれサニタイザーを適用しない場合と独自のサニタイザーを適用した場合の効果を確認できます。

「なし」ボタンをクリックすると、サニタイザーが適用されていないため、入力と出力が一致していることが確認できるはずです。
「allowScript」ボタンをクリックすると、`<script>` 要素は存在するものの、`<button>` 要素は除去されます。
この手法を使えば安全な HTML を生成できますが、必ずしもそうする必要はありません。

{{EmbedLiveSample("setHTMLUnsafe() ライブサンプル","100","450px")}}

### `setHTMLUnsafe()` を `runScripts` と共に使用

この例では、`runScripts` オプションを使用してスクリプトの実行を許可する場合を示しています。使用には注意が必要です。

```js
// 信頼できるソースから取得した HTML
const htmlString =
  "<script src='example.js'></script><p>その他のコンテンツ</p>";

// シャドウルート要素を取得
const shadow = document.querySelector("#host").shadowRoot;

// サニタイザーを渡さないため、<script> 要素は保持され、
// 挿入後にスクリプトも実行される
shadow.setHTMLUnsafe(htmlString, {
  runScripts: true,
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("ShadowRoot.setHTML()")}}
- {{domxref("ShadowRoot.innerHTML")}}
- {{domxref("Element.setHTML()")}} および {{domxref("Element.setHTMLUnsafe()")}}
- {{domxref("Document.parseHTML_static", "Document.parseHTML()")}} および {{domxref("Document.parseHTMLUnsafe_static", "Document.parseHTMLUnsafe()")}}
- [HTML 無害化 API](/ja/docs/Web/API/HTML_Sanitizer_API)

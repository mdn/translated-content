---
title: "HTMLIFrameElement: srcdoc プロパティ"
short-title: srcdoc
slug: Web/API/HTMLIFrameElement/srcdoc
l10n:
  sourceCommit: 41a472e5bad6c6d2698d6e85c1172909cb102fa1
---

{{APIRef("HTML DOM")}}

> [!WARNING]
> このプロパティは入力を HTML として構文解析し、フレームの DOM に結果を書き込みます。
> このような API は[インジェクションシンク](/ja/docs/Web/API/Trusted_Types_API#概念と使い方)として知られており、入力が攻撃者からのものである場合、[クロスサイトスクリプティング (XSS)](/ja/docs/Web/Security/Attacks/XSS) 攻撃の経路となる可能性があります。
>
> 文字列の代わりに常に `TrustedHTML` オブジェクトを代入し、[信頼型を強制する](/ja/docs/Web/API/Trusted_Types_API#csp_を使用した信頼型の強制)ことで、このリスクを軽減できます。
> 詳しくは[セキュリティ上の考慮事項](#セキュリティ上の考慮事項)を参照してください。

{{domxref("HTMLIFrameElement")}} インターフェイスの **`srcdoc`** プロパティは、フレームの文書のインライン HTML マークアップを取得または設定します。

これは、{{htmlelement("iframe")}} の [`srcdoc`](/ja/docs/Web/HTML/Reference/Elements/iframe#srcdoc) 属性を反映します。

## 値

プロパティを取得すると、フレームの文書をシリアライズした HTML を含む文字列が返されます。
値が設定されていない場合は `undefined` です。

プロパティの設定には、{{domxref("TrustedHTML")}} オブジェクトまたは文字列を指定できます。
入力は HTML 文書として解析され、フレームの内容が結果に置き換えられます。

### 例外

- {{jsxref("TypeError")}}
  - : [信頼型](/ja/docs/Web/API/Trusted_Types_API)が[CSP によって強制](/ja/docs/Web/API/Trusted_Types_API#csp_を使用した信頼型の強制)され、デフォルトポリシーが定義されていない場合に、プロパティに文字列を設定した場合に発生します。

## 解説

**`srcdoc`** プロパティは、`<iframe>` 要素の [`srcdoc`](/ja/docs/Web/HTML/Reference/Elements/iframe#srcdoc) 属性の内容を反映し、{{htmlelement("iframe")}}に属する HTML 文書を設定または取得するために使用できます。

プロパティを設定する場合、入力は {{glossary("doctype", "doctype ディレクティブ")}}、{{htmlelement("html")}}、{{htmlelement("body")}}、その他のタグを含む有効な HTML 文書を定義する必要があります。
ただし、ブラウザーは通常、不正なマークアップにも寛容であり、多くは本文の内容だけを含む入力をレンダリングしようとします。

ブラウザーが対応するマークアップであれば、{{glossary("shadow tree", "シャドウルート")}}を含めて解析またはシリアライズできます。

この属性を設定すると、{{domxref("HTMLIFrameElement.src", "src")}} プロパティに設定された値を上書きします。

### セキュリティの注意事項

`srcdoc` プロパティは、デフォルトですべての HTML マークアップをフレーム内で実行できるようにします。
フレームがコンテンツセキュリティポリシー (CSP) の [`sandbox` ディレクティブ](/ja/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/sandbox) を使用してサンドボックス化されていない場合（またはサンドボックス化されていて [`allow-same-origin`](/ja/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/sandbox#allow-same-origin) を含む場合）、親と同一オリジンになります。
つまり、フレームは親の DOM とリソースに完全にアクセスでき、逆も同様です。

ユーザーから提供された潜在的に安全でない文字列を無害化せずにフレームへ注入すると、これは[クロスサイトスクリプティング (XSS)](/ja/docs/Web/Security/Attacks/XSS) 攻撃の重要な経路になります。
たとえば、ユーザー由来の HTML 文字列をフレームに渡して文書へ追加する次のコードを考えてみましょう。

```js
const untrustedStringFromUser = `<!doctype html><script src="http://evil.com/naughty.js"></script>`;
const iframe = document.createElement("iframe");
iframe.srcdoc = untrustedStringFromUser;
document.body.appendChild(iframe);
```

フレームが親文書へアクセスする必要がない場合は、`allow-same-origin` の値を含めない CSP サンドボックスを使用してリスクを軽減できます。
フレームはオリジンをまたぐリソースとして扱われ、攻撃は大幅に制限されます。
一般的な CSP を使用して、スクリプトやその他のリソースの取得元を制限することもできます。

文字列の代わりに常に {{domxref("TrustedHTML")}} オブジェクトを代入し、[`require-trusted-types-for`](/ja/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/require-trusted-types-for) CSP ディレクティブを使用して[信頼型を強制](/ja/docs/Web/API/Trusted_Types_API#csp_を使用した信頼型の強制)することで、リスクをさらに軽減できます。
これにより、入力は変換関数を通過し、挿入前に潜在的に危険なマークアップを除去するための[無害化](/ja/docs/Web/Security/Attacks/XSS#無害化)処理を行う機会が得られます。

## 例

### iframe から HTML を読み取る

`srcdoc` を読み取ると、ユーザーエージェントは iframe の文書をシリアライズします。

以下の HTML があるとします。

```html
<iframe
  id="example"
  srcdoc="<!doctype html><body><p>Hello World!</p></body>"></iframe>
```

次のようにしてマークアップを取得して記録できます。

```js
const frame = document.querySelector("#example");
const frameDoc = frame.srcdoc;
console.log(frameDoc); // "<!doctype html><body><p>Hello World!</p></body>"
```

### フレームのインラインソースを置換する

この例では、フレームの `srcdoc` プロパティに HTML を代入してフレームの文書を置き換えます。
XSS のリスクを軽減するため、まず HTML を含む文字列から `TrustedHTML` オブジェクトを作成し、そのオブジェクトを `srcdoc` に代入します。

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
const untrustedString =
  "<!doctype html><body><p>I might be XSS</p><img src='x' onerror='alert(1)'></body>";

// ポリシーを使用して TrustedHTML インスタンスを作成
const trustedHTML = policy.createHTML(untrustedString);

// 信頼された文字列を含む TrustedHTML を注入
const frame = document.querySelector("#example");
const frameDoc = frame.srcdoc;
```

> [!WARNING]
> `srcdoc` に文字列を直接代入することはできますが、挿入する文字列に潜在的に悪意のあるコンテンツが含まれる可能性がある場合、これは[セキュリティリスク](#セキュリティ上の考慮事項)になります。
> コンテンツを挿入前に無害化するために `TrustedHTML` を使用し、[信頼型を強制する](/ja/docs/Web/API/Trusted_Types_API#csp_を使用した信頼型の強制)ための CSP ヘッダーを設定してください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

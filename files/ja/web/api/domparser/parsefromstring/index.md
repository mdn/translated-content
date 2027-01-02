---
title: "DOMParser: parseFromString() メソッド"
short-title: parseFromString()
slug: Web/API/DOMParser/parseFromString
l10n:
  sourceCommit: ca4b3f28ed0e1ae9817e84a2eab11c2184a0603b
---

{{APIRef("DOMParser")}}

> [!WARNING]
> このメソッドは入力を HTML として構文解析し、結果を DOM に書き込むものです。
> このような API は[インジェクションシンク](/ja/docs/Web/API/Trusted_Types_API#概念と使い方)として知られており、入力が攻撃者からのものである場合、[クロスサイトスクリプティング (XSS)](/ja/docs/Web/Security/Attacks/XSS) 攻撃の経路になる可能性があります。
>
> 文字列の代わりに常に `TrustedHTML` オブジェクトを渡し、[信頼型を強制する](/ja/docs/Web/API/Trusted_Types_API#csp_を使用した信頼型の強制)ことで、このリスクを軽減できます。
> 詳しくは[セキュリティ上の考慮事項](#セキュリティ上の考慮事項)を参照してください。

**`parseFromString()`** は {{domxref("DOMParser")}} インターフェイスのメソッドで、HTML または XML を含む入力を構文解析し、{{domxref("Document/contentType", "contentType")}} プロパティで指定された型の {{domxref("Document")}} を返します。

> [!NOTE]
> 静的メソッドの [`Document.parseHTMLUnsafe()`](/ja/docs/Web/API/Document/parseHTMLUnsafe_static) は、HTML マークアップを {{domxref("Document")}} に構文解析する、人間工学的な代替手段を提供します。

## 構文

```js-nolint
parseFromString(input, mimeType)
```

### 引数

- `input`
  - : 構文解析する {{domxref("TrustedHTML")}} インスタンスまたは文字列です。
    マークアップには、{{Glossary("HTML")}}、{{Glossary("XML")}}、{{Glossary("XHTML")}}、{{Glossary("SVG")}} のいずれかの文書が含まれている必要があります。
- `mimeType`
  - : 文字列を構文解析する際に XML パーサーと HTML パーサーのどちらを使用するかを指定する文字列です。

    許可された値は次のとおりです。
    - `text/html`
    - `text/xml`
    - `application/xml`
    - `application/xhtml+xml`
    - `image/svg+xml`

### 返値

指定された `mimeType` に一致する {{domxref("Document/contentType", "contentType")}} を持つ {{domxref("Document")}} です。

> [!NOTE]
> ブラウザーは実際には {{domxref("HTMLDocument")}} または {{domxref("XMLDocument")}} オブジェクトを返す場合があります。
> これらは {{domxref("Document")}} から派生しており、新しい属性は追加していません。基本的に同等です。

### 例外

- {{jsxref("TypeError")}}
  - : 次の場合に発生します。
    - `mimeType` に[許可された値](#mimetype)のいずれでもない値が渡された場合。
    - [信頼型が CSP によって強制され](/ja/docs/Web/API/Trusted_Types_API#csp_を使用した信頼型の強制)、デフォルトポリシーが定義されていない場合に、`input` に文字列が渡された場合。

## 解説

**`parseFromString()`** メソッドは、HTML または XML を含む入力を構文解析し、`mimeType` に一致する {{domxref("Document/contentType", "contentType")}} を持つ {{domxref("Document")}} を返します。
この `Document` は、関連付けられたページのメイン文書とは別の、メモリー内の完全な DOM を含みます。

`mimeType` が `text/html` の場合、入力は HTML として構文解析され、{{htmlelement("script")}} 要素は実行不可となり、イベントは発生せず、インラインスクリプトを実行するイベントハンドラーは呼び出されません。
文書は {{htmlelement("iframe")}} 要素や {{htmlelement("img")}} 要素で指定されたリソースをダウンロードできますが、基本的に操作不能です。
これは、宣言的シャドウルートを含む HTML 入力を構文解析し、表示中のページに影響を与えずに文書の操作を行う場合に便利です。
例えば、入力ツリーを無害化して、必要に応じて入力の一部を表示中の DOM に注入するために使用できます。

許可されたその他の値 (`text/xml`、`application/xml`、`application/xhtml+xml`、`image/svg+xml`) の場合、入力は XML として構文解析されます。
これは、XML ファイルのインポート、構造の検証、データの抽出を行う場合に便利です。
入力が整形式 XML を表していない場合、返された文書には構文解析エラーの性質を記述する `<parsererror>` ノードが含まれます。

許可されていない `mimeType` の値が渡された場合、[`TypeError`](/ja/docs/Web/JavaScript/Reference/Global_Objects/TypeError) が発生します。

### セキュリティ上の考慮事項

このメソッドは入力をメモリー内の別の DOM に構文解析し、{{htmlelement("script")}} 要素を無効化し、イベントハンドラーが実行されないようにします。
返された文書自体は操作不能ですが、その DOM 内のイベントハンドラーとスクリプトは、表示中の DOM に挿入されると実行できるようになります。
したがって、このメソッドは、潜在的に安全でない入力をまず無害化せずに `Document` に構文解析し、その後コードを実行できる表示中／動作中の DOM に注入することで発生する[クロスサイトスクリプティング (XSS)](/ja/docs/Web/Security/Attacks/XSS) 攻撃の経路になり得ます。

文字列の代わりに常に {{domxref("TrustedHTML")}} オブジェクトを渡し、[`require-trusted-types-for`](/ja/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/require-trusted-types-for) CSP ディレクティブを使用して[信頼型を強制する](/ja/docs/Web/API/Trusted_Types_API#csp_を使用した信頼型の強制)ことで、このリスクを軽減する必要があります。
これにより、入力が変換関数を通過し、注入前に（{{htmlelement("script")}} 要素やイベントハンドラー属性などの）危険なマークアップを除去する機会が得られるため、入力を[無害化](/ja/docs/Web/Security/Attacks/XSS#sanitization)できます。

`TrustedHTML` を使用すると、無害化コードを監査して有効性を確認する箇所を少数に限定できます。インジェクションシンク全体に分散させる必要はありません。
`TrustedHTML` を使用する場合、メソッドに無害化関数を渡す必要はありません。

コードを実行できる要素や属性を入力から除去して無害化した場合でも、ユーザー入力は注意深く扱う必要があります。
例えば、ページが XML 文書内のデータを使用して、その後実行するファイルを取得する場合があります。

## 例

### 信頼型を使用した入力の構文解析

この例では、潜在的に有害な HTML 入力を安全に構文解析し、それを表示中のページの DOM に注入します。

XSS のリスクを軽減するため、HTML を含む文字列から `TrustedHTML` オブジェクトを作成します。
信頼型はすべてのブラウザーで未対応のため、最初に[信頼型 tinyfill](/ja/docs/Web/API/Trusted_Types_API#trusted_types_tinyfill)を定義します。
これは、信頼型 JavaScript API の透過的な代替として機能します。

```js
if (typeof trustedTypes === "undefined")
  trustedTypes = { createPolicy: (n, rules) => rules };
```

次に、入力文字列を {{domxref("TrustedHTML")}} インスタンスへ変換する {{domxref("TrustedTypePolicy/createHTML", "createHTML()")}} を定義する {{domxref("TrustedTypePolicy")}} を作成します。
一般的には、`createHTML()` の実装で [DOMPurify](https://github.com/cure53/DOMPurify) などのライブラリーを使用して、次のように入力を無害化します。

```js
const policy = trustedTypes.createPolicy("my-policy", {
  createHTML: (input) => DOMPurify.sanitize(input),
});
```

次に、この `policy` オブジェクトを使用して、潜在的に安全でない入力文字列から `TrustedHTML` オブジェクトを作成し、それを `Document` に構文解析します。
入力にこれらの要素がなくても、結果の `Document` はルート要素として `<html>`、`<head>`、`<body>` を持つ完全な HTML 文書になります。

```js
// 潜在的に悪意のある文字列
const untrustedString = "<p>I might be XSS</p><img src='x' onerror='alert(1)'>";

// ポリシーを使用して TrustedHTML インスタンスを作成
const trustedHTML = policy.createHTML(untrustedString);

// TrustedHTML（信頼された文字列を含む）を構文解析
const safeDocument = parser.parseFromString(trustedHTML, "text/html");
```

`safeDocument` には、ポリシーに従って有害な要素を除去した DOM が含まれます。
以下では、{{domxref("Element.replaceWith()")}} を使用して、表示中の DOM の `body` を文書の `body` に置き換えます。新しい `body` 内のスクリプトや、イベントハンドラーが発生したときのコードが実行されます。

```js
document.body.replaceWith(safeDocument.body);
```

### XML、SVG、HTML の構文解析

以下のコードは、メソッドを使用して各コンテンツ種別を構文解析する方法を示します。
実際のコードでは信頼型を使用すべきですが、簡潔さを重視して省略しています。

```js
const parser = new DOMParser();

const xmlString = "<warning>Beware of the tiger</warning>";
const doc1 = parser.parseFromString(xmlString, "application/xml");
console.log(doc1.contentType); // "application/xml"

const svgString = '<circle cx="50" cy="50" r="50"/>';
const doc2 = parser.parseFromString(svgString, "image/svg+xml");
console.log(doc2.contentType); // "image/svg+xml"

const htmlString = "<strong>Beware of the leopard</strong>";
const doc3 = parser.parseFromString(htmlString, "text/html");
console.log(doc3.contentType); // "text/html"

console.log(doc1.documentElement.textContent);
// "Beware of the tiger"

console.log(doc2.firstChild.tagName);
// "circle"

console.log(doc3.body.firstChild.textContent);
// "Beware of the leopard"
```

上記の `application/xml` と `image/svg+xml` の MIME タイプは機能的には同等です。後者には SVG 固有の構文解析ルールは含まれません。

### エラー処理

整形式の XML を表していない文字列をXMLパーサーで使用する場合、 `parseFromString` によって返される {{domxref("XMLDocument")}} には、構文解析エラーの性質を記述した `<parsererror>` ノードが含まれます。

```js
const parser = new DOMParser();

const xmlString = "<warning>Beware of the missing closing tag";
const doc = parser.parseFromString(xmlString, "application/xml");
const errorNode = doc.querySelector("parsererror");
if (errorNode) {
  // 構文解析に失敗
} else {
  // 構文解析に成功
}
```

さらに、構文解析エラーがブラウザーの JavaScript コンソールに報告される場合があります。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("XMLSerializer")}}
- {{jsxref("JSON.parse()")}} - {{jsxref("JSON")}} 文書で対応するもの。

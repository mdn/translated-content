---
title: "Worker: Worker() コンストラクター"
short-title: Worker()
slug: Web/API/Worker/Worker
l10n:
  sourceCommit: 41a472e5bad6c6d2698d6e85c1172909cb102fa1
---

{{APIRef("Web Workers API")}}{{AvailableInWorkers("window_and_worker_except_service")}}

> [!WARNING]
> `url` 引数に渡されたスクリプトは実行されます。
> このような API は[インジェクションシンク](/ja/docs/Web/API/Trusted_Types_API#概念と使い方)として知られ、入力が攻撃者から提供されたものである場合は、[クロスサイトスクリプティング (XSS)](/ja/docs/Web/Security/Attacks/XSS) 攻撃の経路になり得ます。
>
> スクリプトを読み込むことができる場所を制限する[コンテンツセキュリティポリシー (CSP)](/ja/docs/Web/HTTP/Guides/CSP)を設定し、文字列の代わりに常に {{domxref("TrustedScriptURL")}} オブジェクトを代入し、[信頼型を強制する](/ja/docs/Web/API/Trusted_Types_API#csp_を使用した信頼型の強制)ことで、このリスクを軽減できます。
> 詳しくは、[セキュリティの注意事項](#セキュリティの注意事項)を参照してください。

**`Worker()`** コンストラクターは、指定された URL でクラシックスクリプトまたはモジュールを実行する {{domxref("Worker")}} オブジェクトを作成します。

## 構文

```js-nolint
new Worker(url)
new Worker(url, options)
```

### 引数

- `url`
  - : ワーカーが実行するスクリプトまたはモジュールの URL を表す {{domxref("TrustedScriptURL")}} オブジェクトまたは文字列です。

    呼び出し元の文書と同一オリジンであるか、`blob:` または `data:` URL でなければなりません。
    URL は、現在の HTML ページの位置からの相対パスとして解決されます。

- `options` {{optional_inline}}
  - : オブジェクトを作成するときに設定できるオプションプロパティを持つオブジェクトです。以下のプロパティが使用できます。
    - `credentials`
      - : モジュールワーカーへモジュールをインポートする際、ブラウザーが資格情報を送信するかどうかを指定する文字列です。
        設定可能な値は [`fetch()` リクエスト](/ja/docs/Web/API/RequestInit)に指定できるものと同じで、`omit`、`same-origin`、`include` です。
        デフォルトは `same-origin` （同一オリジンのリクエストでのみ資格情報を含める）です。

        クラシックワーカーでは無視されます。
    - `name`
      - : 文字列で、ワーカーのスコープを表す {{domxref("DedicatedWorkerGlobalScope")}} を識別する名前を指定します。これは主に、デバッグで役に立ちます。
    - `type`
      - : 作成するワーカーの種類を指定する文字列です。
        使用できる値は `classic` または `module` です。
        デフォルトは `classic`です。

### 例外

- `NetworkError` {{domxref("DOMException")}}
  - : ワーカースクリプトの MIME タイプが正しくない場合に発生します。
    常に `text/javascript` であるべきです（歴史的な理由から[古い JavaScript の MIME タイプ](/ja/docs/Web/HTTP/Guides/MIME_types#javascript_の歴史的な_mime_タイプ)も受け入れられる場合があります）。
- `SecurityError` {{domxref("DOMException")}}
  - : 文書がワーカーを起動することが許可されていない場合、例えば、 URL が不正な構文であったり、同一オリジンポリシーに違反していたりした場合に発生します。
- `SyntaxError` {{domxref("DOMException")}}
  - : `url` を構文解析できない場合に発生します。
- {{jsxref("TypeError")}}
  - : [信頼型](/ja/docs/Web/API/Trusted_Types_API)が [CSP によって強制されている](/ja/docs/Web/API/Trusted_Types_API#csp_を使用した信頼型の強制)場合で、かつデフォルトポリシーが定義されていないときに、`url` 引数に文字列が渡された場合に発生します。

## 解説

**`Worker()`** コンストラクターは、指定された URL にあるクラシックスクリプトまたはモジュールを実行する {{domxref("Worker")}} オブジェクトを作成します。

スクリプトは、関連付けられた文書と[同一オリジン](/ja/docs/Web/Security/Defenses/Same-origin_policy)でなければなりませんが、自身がオリジンをまたぐスクリプトやモジュールをインポートすることはできます（CORS その他の制約が許可する場合）。
オリジンをまたぐワーカーが必要な場合は、ユーザーは中間の同一オリジンワーカーまたは blob から読み込む必要があります。

### モジュールワーカーとクラシックワーカー

クラシックワーカーはクラシックスクリプトから生成される一方、モジュールワーカーは [ECMAScript モジュール](/ja/docs/Web/JavaScript/Guide/Modules)から生成されます。
ワーカーの種類は、ワーカーコンストラクターのオプション、ワーカースクリプトの取得方法、実行方法に影響します。

以下のコードは、クラシックワーカーを生成する 2つの方法と、モジュールワーカーを生成するために `"module"` の `type` を指定する方法を示しています。
いずれの場合も、スクリプトは読み込み元の文書と同一オリジンであり、起動文書の位置からの相対パスとして解決されなければなりません。

```js
// クラシックワーカーを生成
const worker1 = new Worker("worker_classic.js");
const worker2 = new Worker("worker_classic.js", {
  type: "classic",
});

// モジュールワーカーを生成
const worker3 = new Worker("worker_module.js", {
  type: "module",
});
```

モジュールワーカーとその依存関係は、ECMAScript モジュールの意味論を使用して読み込まれ、実行されます。

- 静的 [`import` 文](/ja/docs/Web/JavaScript/Reference/Statements/import)を介して依存関係をインポートします。
- [CORS](/ja/docs/Web/HTTP/Guides/CORS)を使用して非同期に取得します。
- コードを実行する前に、すべてのモジュールを解決します。
- `Content-Type: text/javascript` のメディア種別で提供する必要があります。
- {{glossary("Strict mode", "厳格モード")}}で実行されます。

クラシックワーカーはスクリプトとして取得され、実行されます。

- {{domxref("WorkerGlobalScope.importScripts()")}} メソッドを使用して依存スクリプトをインポートします。
- `no-cors` モードで同期的に取得します。

### スクリプトまたはモジュールのインポート

モジュールワーカーは、[`import` 文](/ja/docs/Web/JavaScript/Reference/Statements/import)を使用して [ECMAScript モジュール](/ja/docs/Web/JavaScript/Guide/Modules)をインポートできます。
モジュールは CORS を使用して取得されるため、オリジンをまたぐモジュールを読み込むには、{{httpheader("Access-Control-Allow-Origin")}} ヘッダーを設定する必要があります。
開発者は、オリジンをまたぐインポートで資格情報を送信するかどうかを指定できます。

クラシックワーカーは、{{domxref("WorkerGlobalScope.importScripts()")}} メソッドを使用してスクリプトをインポートできますが、モジュールはインポートできません。
モジュールとは異なり、スクリプトは `no-cors` モードで取得され、サーバーが適切な CORS ヘッダーを設定していなくても、オリジンをまたぐリクエストで指定できます。
資格情報は同一オリジンのインポートでは送信されますが、オリジンをまたぐリクエストでは通常送信されません。

文書に[コンテンツセキュリティポリシー (CSP)](/ja/docs/Web/HTTP/Guides/CSP)がある場合、インポートするスクリプトまたはモジュールのオリジンを許可する必要があります。
モジュールの場合、許可するソースは `worker-src` （フォールバック先は `script-src` および `default-src` ディレクティブ）で指定します。クラシックスクリプトの場合、ソースは `script-src` （フォールバック先は `default-src` ディレクティブ）で指定します。

### `data:` URL と `blob:` URL

`data:` URL は `url` 引数に渡すことができますが、[不透明なオリジン](/ja/docs/Glossary/Origin#不透明なオリジン)を持ち、その所有者を含む他のすべてのオリジンに対してオリジンをまたぐことになります。

したがって、ワーカーは `postMessage()` を使用して所有者との通信はできますが、その他の外部リソースへのアクセスは大幅に制限されます。
例えば、ワーカーの `fetch()` リクエストは自身のサイトに対してオリジンをまたぐことになり、任意のオリジンへのリクエストは CORS により許可される必要があります。

可能な場合は、代わりに、文書から作成したオリジンを継承する `blob:` URL を使用すべきです。
これにより、`blob:` URL を使用して作成したワーカーは、それを作成したページと同一オリジンになります。
ワーカーへ読み込めるリソースを制限する[コンテンツセキュリティポリシー (CSP)](/ja/docs/Web/HTTP/Guides/CSP)を使用している場合は、`blob:` オリジンを許可する必要があります。

### バンドラーの考慮事項

[webpack](https://webpack.js.org/guides/web-workers/)、[Vite](https://vite.dev/guide/features.html#web-workers)、[Parcel](https://parceljs.org/languages/javascript/#web-workers)などのバンドラーでは、[`import.meta.url`](/ja/docs/Web/JavaScript/Reference/Operators/import.meta#url)からの相対 URL を `Worker()` コンストラクターに渡すことを推奨しています。

例えば次のようになります。

```js
const myWorker = new Worker(new URL("worker.js", import.meta.url));
```

これにより、パスは現在の HTML ページではなく現在のスクリプトを基準に解決されます。そのため、バンドラーは名前変更などの最適化を安全に行うことができます（そうでない場合、`worker.js` URL がバンドラーによって制御されていないファイルを指す可能性があり、バンドラーは何も仮定できないためです）。

### セキュリティの注意事項

`url` 引数で指定されたスクリプトまたはモジュールはウェブワーカーのコンテキストで実行され、自身が同一オリジンやオリジンをまたぐその他のスクリプトをインポートすることがあります。
`url` がユーザーから提供された場合、[クロスサイトスクリプティング (XSS)](/ja/docs/Web/Security/Attacks/XSS) 攻撃の経路になり得ます。

ウェブワーカーは所有する文書やウィンドウへ直接アクセスできませんが、信頼されないオリジンから任意の URL を受け入れて実行することは、それでも非常に危険です。
モジュールワーカーではクラシックワーカーと異なり、CORS がオリジンをまたぐリソースのリクエストを制御します。

ウェブサイトでは、[`worker-src`](/ja/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/worker-src) ディレクティブ（フォールバックは [`child-src`](/ja/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/child-src)、[`script-src`](/ja/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/script-src)、[`default-src`](/ja/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/default-src)）を持つ[コンテンツセキュリティポリシー (CSP)](/ja/docs/Web/HTTP/Guides/CSP)を使用し、実行を許可するスクリプトを制御すべきです。
これにより、スクリプトを現在のオリジン、特定のオリジンの集合、または特定のファイルに制限できます。

このプロパティを使用し、（[`require-trusted-types-for`](/ja/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/require-trusted-types-for) CSP ディレクティブを使用して）[信頼型を強制する](/ja/docs/Web/API/Trusted_Types_API#csp_を使用した信頼型の強制)場合は、文字列の代わりに常に {{domxref("TrustedScriptURL")}} オブジェクトを代入する必要があります。
これにより、入力は変換関数を通過することになり、ワーカーが取得する前に、その関数によって URL の拒否または変更が可能になります。

## 例

簡潔にするため、以下の例のうち最初の例だけが信頼型を使用しています。
本番環境のコードでは、ユーザーから発生したデータをインジェクションシンクに渡す際は、常に信頼型を使用すべきです。

### 信頼型の使用

XSS のリスクを軽減するために、ワーカーの URL に文字列ではなく、常に `TrustedScriptURL` インスタンスを渡すべきです。
また、他の理由で信頼型を強制し、`CSP: worker-src` により許可された一部のソースを使用できるようにする場合も、同様にする必要があります。

信頼型はまだすべてのブラウザーで対応しているわけではないため、まず[信頼型 tinyfill](/ja/docs/Web/API/Trusted_Types_API#信頼型_tinyfill)を定義します。
これは、信頼型 JavaScript API の透過的な代替として機能します。

```js
if (typeof trustedTypes === "undefined")
  trustedTypes = { createPolicy: (n, rules) => rules };
```

次に、入力文字列を {{domxref("TrustedScriptURL")}} インスタンスに変換する {{domxref("TrustedTypePolicy/createScriptURL", "createScriptURL()")}} メソッドを定義する {{domxref("TrustedTypePolicy")}} を作成します。

この例では、`workerScriptAllowList` 配列ですでに定義された URL セットを許可し、その他のスクリプトを記録するものとします。

```js
const workerScriptAllowList = [
  // 許可する URL のリスト
];
const policy = trustedTypes.createPolicy("worker-url-policy", {
  createScriptURL(input) {
    if (workerScriptAllowList.includes(input)) {
      return input; // スクリプトを許可
    }
    console.log(`workerScriptAllowList に含まれないスクリプト: ${input}`);
    return ""; // スクリプトをブロック
  },
});
```

次に、`policy` オブジェクトを使用して、安全性が保証されていない可能性のある入力文字列から `trustedScriptURL` オブジェクトを作成し、これをワーカーに渡します。

```js
// 安全性が保証されていない可能性のあるワーカー URL
// untrustedScriptURL は workerScriptAllowList 配列に含めない
const untrustedScriptURL = "https://evil.example.com/naughty.js";

// ポリシーを使用して TrustedScriptURL インスタンスを作成
const trustedScriptURL = policy.createScriptURL(untrustedScriptURL);

// 信頼できる URL を使用してワーカーを生成
const myWorker = new Worker(trustedScriptURL);
```

### クラシックワーカーの生成

次のコードスニペットは、`Worker()` コンストラクターを使用してクラシック {{domxref("Worker")}} オブジェクトを作成し、そのオブジェクトを使用する方法を示しています。

```js
const myWorker = new Worker("worker.js");
const first = document.querySelector("input#number1");

first.onchange = () => {
  myWorker.postMessage(first.value);
  console.log("メッセージがワーカーに送られました");
};
```

完全な例を見るには、[基本的な専用ワーカーの例](https://github.com/mdn/dom-examples/tree/main/web-workers/simple-web-worker)（[専用ワーカーを実行](https://mdn.github.io/dom-examples/web-workers/simple-web-worker/)）を参照してください。

### blob からオリジンをまたぐモジュールワーカーを読み込む

この例は、オリジンをまたぐモジュールワーカースクリプトを取得して読み込み、blob としてワーカーへ読み込む方法を示しています（クラシックスクリプトも同様の方法で読み込めます）。

```js
async function loadWorker() {
  const response = await fetch("https://other_origin.com/worker.js");
  const script = await response.text();

  // 取得したスクリプトを含む blob を作成し、その blob から URL を作成
  const blob = new Blob([script], { type: "application/javascript" });
  const workerUrl = URL.createObjectURL(blob);

  try {
    const worker = new Worker(workerUrl, { type: "module" });
  } catch (e) {
    console.error(`オリジンをまたぐワーカーモジュールの読み込みに失敗: ${e}`);
  }
}
loadWorker();
```

最初のフェッチは CORS を使用して行われるため、`other_origin.com` のレスポンスには次のような {{httpheader("Access-Control-Allow-Origin")}} ヘッダーが必要です。

```http
Access-Control-Allow-Origin "https://my_origin.com"
```

また、CSP を使用している場合は、文書へ読み込めるように、`worker-src` に `blob:` オリジンを許可する必要があります。

```http
Content-Security-Policy worker-src 'self' https://other_origin.com blob:
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("Worker")}}
- [信頼型 API](/ja/docs/Web/API/Trusted_Types_API)

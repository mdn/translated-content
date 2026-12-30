---
title: "SharedWorker: SharedWorker() コンストラクター"
short-title: SharedWorker()
slug: Web/API/SharedWorker/SharedWorker
l10n:
  sourceCommit: 41a472e5bad6c6d2698d6e85c1172909cb102fa1
---

{{APIRef("Web Workers API")}}

> [!WARNING]
> `url` 引数に渡されたスクリプトは実行されます。
> このような API は[インジェクションシンク](/ja/docs/Web/API/Trusted_Types_API#概念と使い方)として知られ、入力が攻撃者から提供されたものである場合は、[クロスサイトスクリプティング (XSS)](/ja/docs/Web/Security/Attacks/XSS) 攻撃の経路になり得ます。
>
> スクリプトを読み込むことができる場所を制限する[コンテンツセキュリティポリシー (CSP)](/ja/docs/Web/HTTP/Guides/CSP)を設定し、文字列の代わりに常に {{domxref("TrustedScriptURL")}} オブジェクトを代入し、[信頼型を強制する](/ja/docs/Web/API/Trusted_Types_API#csp_を使用した信頼型の強制)ことで、このリスクを軽減できます。
> 詳しくは、`Worker()` コンストラクターの[セキュリティの注意事項](/ja/docs/Web/API/Worker/Worker)を参照してください。

**`SharedWorker()`** コンストラクターは、指定された URL でスクリプトを実行する {{domxref("SharedWorker")}} オブジェクトを作成します。

## 構文

```js-nolint
new SharedWorker(url)
new SharedWorker(url, name)
new SharedWorker(url, options)
```

### 引数

- `url`
  - : ワーカーが実行するスクリプトまたはモジュールの URL を表す {{domxref("TrustedScriptURL")}} オブジェクトまたは文字列です。
    呼び出し元の文書と同一オリジンであるか、`blob:` または `data:` URL でなければなりません。
    URL は、現在の HTML ページの位置からの相対パスとして解決されます。
- `name` {{optional_inline}}
  - : ワーカーのスコープを表す {{domxref("SharedWorkerGlobalScope")}} の識別名を指定する文字列で、同じ共有ワーカーのインスタンスの作成やデバッグに有用です。
- `options` {{optional_inline}}
  - : オブジェクトのインスタンスを作成する際に設定することができる、オプションプロパティを格納したオブジェクト。利用できるプロパティは以下のとおりです。
    - `type`
      - : 作成するワーカーの種類を指定する文字列です。この値には `classic` または `module` を指定することができます。指定しない場合、デフォルトでは `classic` が使用されます。
    - `credentials`
      - : モジュールワーカーへモジュールをインポートする際、ブラウザーが資格情報を送信するかどうかを指定する文字列です。
        設定可能な値は [`fetch()` リクエスト](/ja/docs/Web/API/RequestInit)に指定できるものと同じで、`omit`、`same-origin`、`include`です。
        デフォルトは `same-origin` （同一オリジンのリクエストでのみ資格情報を含める）です。

        クラシックワーカーでは無視されます。
    - `name`
      - : ワーカーのスコープを表す {{domxref("SharedWorkerGlobalScope")}} の識別名を指定する文字列で、主にデバッグのために使用されます。
    - `extendedLifetime`
      - : 共有ワーカーを使用しているすべてのページから移動したり閉じたりした後、短期間保持できるかどうかを示す論理値です。

        ユーザーがページから移動した後も、状態情報をストレージに書き込んだり、サーバーに分析データを送り返したりする作業を行えるようにするためのオプションです。
        ワーカーが保持される正確な時間はブラウザーによって異なり、10 秒から 5 分までの範囲です（Chrome は30秒を使用します）。

        詳しくは、ウェブワーカーの使用の記事にある[共有ワーカー](/ja/docs/Web/API/Web_Workers_API/Using_web_workers#共有ワーカー)を参照してください。
    - `sameSiteCookies`
      - : 文字列で、どの [`SameSite` クッキー](/ja/docs/Web/HTTP/Reference/Headers/Set-Cookie) がワーカーに利用できるかを示します。以下の 2 つの値のいずれかを取ることができます。
        - 'all'
          - : ワーカーでは `SameSite=Strict`, `SameSite=Lax`, `SameSite=None` のクッキーがすべて利用できます。
            このオプションはファーストパーティコンテキストでのみ対応しており、ファーストパーティコンテキストではデフォルトです。
        - 'none'
          - : ワーカーが利用できるのは `SameSite=None` クッキーのみです。このオプションはファーストパーティコンテキストでもサードパーティコンテキストでも対応しており、サードパーティコンテキストではデフォルトです。

> [!WARNING]
> 特定の URL と `name` を持つ共有ワーカーが実行中である場合、`type`、`credentials`、`extendedLifetime` のオプションは固定されます。
> 同じスクリプトと `name` に対して新しい共有ワーカーを生成し、これらのオプションに異なる値を指定するとエラーになります。
> 同じスクリプトに異なるオプションが必要な場合は、異なる `name` を持つ 2つのワーカーを開始してください。

### 例外

- `SecurityError` {{domxref("DOMException")}}
  - : ドキュメントがワーカーの開始を許可されていない場合、例えば URL が無効な構文であったり、同一オリジンポリシーに違反していたり、`sameSiteCookies` の値が指定されたコンテキストで対応していなかった場合に発生します。
- `NetworkError` {{domxref("DOMException")}}
  - : ワーカースクリプトの MIME 型が正しくない場合に発生します。常に `text/javascript` であるべきです（歴史的な理由から[他の JavaScript MIME タイプ](/ja/docs/Web/HTTP/Guides/MIME_types#textjavascript)も受け入れられるかもしれません）。
- `SyntaxError` {{domxref("DOMException")}}
  - : `url` を構文解析できない場合に発生します。
- {{jsxref("TypeError")}}
  - : [信頼型](/ja/docs/Web/API/Trusted_Types_API)が [CSP によって強制されている](/ja/docs/Web/API/Trusted_Types_API#csp_を使用した信頼型の強制)場合で、かつデフォルトポリシーが定義されていないときに、`url` 引数に文字列が渡された場合に発生します。

## 解説

**`SharedWorker()`** コンストラクターは、指定された URL にあるクラシックスクリプトまたはモジュールを実行する {{domxref("SharedWorker")}} オブジェクトを作成します。

スクリプトは、関連付けられた文書と[同一オリジン](/ja/docs/Web/Security/Defenses/Same-origin_policy)でなければなりませんが、自身がオリジンをまたぐスクリプトやモジュールをインポートすることはできます（CORS その他の制約が許可する場合）。
オリジンをまたぐワーカーが必要な場合は、ユーザーは中間の同一オリジンワーカーまたは blob から読み込む必要があります。

詳しくは、`Worker()` コンストラクターの[解説](/ja/docs/Web/API/Worker/Worker)を参照してください。

## 例

簡潔にするため、以下の例では[信頼型](/ja/docs/Web/API/Trusted_Types_API)を使用していません。
本番環境のコードでは、ユーザーから発生したデータをインジェクションシンクに渡す際は、常に信頼型を使用すべきです。

例については、`Worker()` コンストラクターの例にある[信頼型の使用](/ja/docs/Web/API/Worker/Worker)を参照してください。

### 基本的な使い方

以下のコードでは、`SharedWorker()` コンストラクターを使用して {{domxref("SharedWorker")}} オブジェクトを作成し、その後にそのオブジェクトを使用する方法を示しています。

```js
const myWorker = new SharedWorker("worker.js");

myWorker.port.start();

[first, second].forEach((input) => {
  input.onchange = () => {
    myWorker.port.postMessage([first.value, second.value]);
    console.log("ワーカーにメッセージを送信");
  };
});

myWorker.port.onmessage = (e) => {
  result1.textContent = e.data;
  console.log("ワーカーからメッセージを受信");
};
```

完全な例は、[基本的な共有ワーカーの例](https://github.com/mdn/dom-examples/tree/main/web-workers/simple-shared-worker)（[共有ワーカーを実行](https://mdn.github.io/dom-examples/web-workers/simple-shared-worker/)）を参照してください。

### 実行中のワーカーを生成すると既存のワーカーを再利用する

実行中の共有ワーカーと同じオプションで新しい共有ワーカーを生成すると、既存の共有ワーカーを再利用します。

```js
const worker1 = new SharedWorker("./worker.js");

// これは worker1 を worker2 に再利用する
const worker2 = new SharedWorker("./worker.js");
```

### オプション付きで共有ワーカーを生成する

以下のコードは、`extendedLifetime` オプションを指定して `SharedWorker()` コンストラクターを使用し、{{domxref("SharedWorker")}} オブジェクトを作成する方法を示しています。

```js
const worker = new SharedWorker("worker.js", { extendedLifetime: true });

worker.addEventListener("error", (event) => {});
```

対応している場合、この共有ワーカーはユーザーがページから移動した後も短期間存続します。

### 異なるオプションを持つ共有ワーカー

この例は、それぞれ固有の名前を指定することで、異なるコンストラクターオプションを持つ共有ワーカーを開始する方法を示します。

まず、同じスクリプトと `name` を異なるオプションで使用した場合に何が起こるかを示します。
このコードは、あるインスタンスが `extendedLifetime` オプションを設定し、別のインスタンスが設定しないため、コンソールに `worker2 error on instantiation:` と記録します。
異なる `type` または `credentials` の値を設定した場合も同じことが起こります。

```js
const worker = new SharedWorker("worker.js", { extendedLifetime: true });

// 異なるオプションで同じ共有ワーカーを生成
const worker2 = new SharedWorker("worker.js");

// コンストラクターエラーを処理
worker2.addEventListener("error", (event) => {
  console.log(`worker2 error on instantiation: ${event}`);
});
```

以下のコードは、同じスクリプトから異なる名前とオプションを指定して、2つ目のワーカーを作成します。
共有ワーカーが異なるため、コンソールにはエラーが記録されません。

```js
const worker = new SharedWorker("worker.js", { extendedLifetime: true });

// worker.js の 2つ目のインスタンスを開始
const worker2 = new SharedWorker("./worker.js", {
  name: "worker2",
  credentials: "omit",
});

worker2.port.start();
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- 所属先の {{domxref("SharedWorker")}} インターフェイス。

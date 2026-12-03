---
title: エージェントの通信と連携
slug: Web/JavaScript/Guide/Agent_communication_and_coordination
l10n:
  sourceCommit: edc9ab5479d1253d9edd93bfe90dd1d100605c26
---

**エージェント**は、自律的に JavaScript を実行するものを表す、JavaScript の正式な用語です。記述した JavaScript のほとんどは単一のスレッドで実行されますが、[ウェブワーカー](/ja/docs/Web/API/Web_Workers_API)などの特定のプラットフォーム API を使って、スレッドを追加で作成することもできます。

このガイドでは、スレッドの連携に関するコンピューターサイエンスの一般的な概念と、JavaScript での実装方法について説明します。また、スレッド間の通信を可能にする API、{{domxref("Worker/postMessage", "postMessage()")}}、{{jsxref("SharedArrayBuffer")}}、{{jsxref("Atomics")}} についても紹介します。

この記事を読む前に、[型付き配列](/ja/docs/Web/JavaScript/Guide/Typed_arrays)を理解しておくことをお勧めします。その後、[実行モデル](/ja/docs/Web/JavaScript/Reference/Execution_model)のリファレンスを読めば、技術的な詳細について理解を深められます。

> [!NOTE]
> この記事では、「スレッド」と「エージェント」を同じ意味で使用します。エージェントは JavaScript エンジンの抽象概念であり、スレッドは実装の詳細です。エージェントは、オペレーティングシステムの別スレッドで実行される場合と、そうでない場合があります。技術的には、JavaScript でやり取りできるのはエージェントだけなので、どこでも「エージェント」と呼ぶべきです。しかし、ロックのようなコンピューターサイエンスの一般的な概念について話す場合は、「スレッド」と呼ぶほうが自然です。
>
> また、このガイドは [AI エージェント](https://en.wikipedia.org/wiki/AI_agent)<sup>(英語)</sup>とは関係ありません。

## エージェント間の通信

JavaScript 言語仕様には、エージェントを作成したり、別のエージェントへの参照を取得したり、エージェント間でデータを交換したりする API はありません。「ワーカー」という概念はウェブと Node.js の両方にありますが、それぞれの API は大きく異なります。このガイドでは[ウェブワーカー](/ja/docs/Web/API/Web_Workers_API)を使用します。

### エージェントの作成

親エージェントは、{{domxref("Worker/Worker", "Worker()")}} コンストラクターを使って子エージェントを作成し、その参照を保持します。

```js
// -- main.js --
const worker = new Worker("./worker.js", { type: "module" });
```

親エージェントにはウィンドウまたは別のワーカーを指定できます。たとえば、この例をブラウザーで実行するには、HTML ファイルから `main.js` を参照します。

```html
<script src="main.js" type="module"></script>
```

### メッセージによる通信

2 つのエージェントは _メッセージ_ を使って通信します。メッセージは _メッセージチャネル_ を通じて送信されます。親エージェント（ここでは `main.js`）とその子エージェント（ここでは `worker.js`）にはデフォルトでメッセージチャネルがあり、それぞれのデフォルトポートに接続されています。

- `main.js` は {{domxref("Worker/postMessage", "worker.postMessage()")}} を使ってメッセージを送信し、`worker` オブジェクトの {{domxref("Worker/message_event", "message")}} イベントを使ってメッセージを受信します。
- `worker.js` は {{domxref("DedicatedWorkerGlobalScope/postMessage", "self.postMessage()")}} を使ってメッセージを送信し、`self` の {{domxref("DedicatedWorkerGlobalScope/message_event", "message")}} イベントを使ってメッセージを受信します。

ただし、これで通信できるのは作成元と、作成元が作成したエージェントの間に限られます。任意の 2 つのエージェントを通信させるには、専用の {{domxref("MessageChannel")}} を使う必要があります。その {{domxref("MessagePort")}} オブジェクトの一方をデフォルトチャネル経由でワーカーに渡し、その後はそのポートだけを使用します。

```js
// -- main.js --
const worker = new Worker("./worker.js", { type: "module" });
const { port1, port2 } = new MessageChannel();

// [port2] 引数については後で説明
worker.postMessage({ hereIsYourPort: port2 }, [port2]);

// メッセージを受信できるようポートを準備
port1.start();
```

```js
// -- worker.js --
// モジュール内でのみ使える最上位 await を使用
// ポートの受信後に後続コードを評価
const port = await new Promise((resolve, reject) => {
  self.addEventListener(
    "message",
    (e) => {
      const port = e.data.hereIsYourPort;
      if (!(port instanceof MessagePort)) {
        reject(new Error("専用ポートが必要です"));
        return;
      }
      resolve(port);
    },
    { once: true },
  );
});

// メッセージを受信できるようポートを準備
port.start();
```

> [!NOTE]
> 以降の例では、`main.js` と `worker.js` の先頭にこれらの行があるものとします。これらの行は繰り返し記載しません。

これで、各エージェントは {{domxref("MessagePort/postMessage", "postMessage()")}} を呼び出し、`MessagePort` オブジェクトの {{domxref("MessagePort/message_event", "message")}} イベントを待ち受けることができます。

メッセージチャネルを使うと、同じスレッドが作成した 2 つのワーカーなど、親子関係にないエージェント同士も接続できます。

```js
const { port1, port2 } = new MessageChannel();
const worker1 = new Worker("./worker1.js", { type: "module" });
const worker2 = new Worker("./worker2.js", { type: "module" });

worker1.postMessage({ hereIsYourPort: port1 }, [port1]);
worker2.postMessage({ hereIsYourPort: port2 }, [port2]);
```

具体例として、数当てゲームを実装します。`main.js` で秘密の数を定義し、`worker.js` がその数を予想します。`main.js` は予想のたびに、正解か、小さすぎるか、大きすぎるかを `worker.js` に伝えます。ワーカーはそれに応じて予想を調整します。以下は、`main.js` が {{domxref("MessageEvent.data")}} を使ってワーカーから予想を受け取り、`port1.postMessage()` を使ってフィードバックを返す例です。

```js
// -- main.js --
const secretNumber = 63;

port1.addEventListener("message", (e) => {
  const workerGuess = e.data;
  console.log("ワーカーの予想:", workerGuess);
  if (workerGuess < secretNumber) {
    port1.postMessage("小さすぎます");
  } else if (workerGuess > secretNumber) {
    port1.postMessage("大きすぎます");
  } else {
    port1.postMessage("正解");
    console.log("ワーカーが秘密の数を正しく予想しました！");
  }
});
```

以下は、ワーカーが `main.js` に予想を送り、そのフィードバックに基づいて予想を調整する例です。

```js
// -- worker.js --
let low = 0;
let high = 100;
let lastGuess = Math.floor((low + high) / 2);

// 初期化直後に最初の予想を送信
port.postMessage(lastGuess);
port.addEventListener("message", (e) => {
  const feedback = e.data;
  if (feedback === "正解") {
    console.log("やった！");
    return;
  }
  if (feedback === "小さすぎます") {
    low = lastGuess + 1;
  } else if (feedback === "大きすぎます") {
    high = lastGuess - 1;
  }
  if (low > high) {
    throw new Error(
      "main.js からのフィードバックに矛盾があり、main が不正をしている疑いがあります",
    );
  }
  lastGuess = Math.floor((low + high) / 2);
  port.postMessage(lastGuess);
});

port.start();
```

ブラウザーで実行すると、ワーカーとメインスレッドは同じ開発者ツールコンソールに出力するため、次のように表示されます。

```plain
ワーカーの予想: 50                              main.js
ワーカーの予想: 75                              main.js
ワーカーの予想: 62                              main.js
ワーカーの予想: 68                              main.js
ワーカーの予想: 65                              main.js
ワーカーの予想: 63                              main.js
ワーカーが秘密の数を正しく予想しました！         main.js
やった！                                        worker.js
```

### コピーまたは転送によるメッセージの送信

`postMessage` には、さまざまな種類の JavaScript 値を渡せます。数当ての例では、予想には数値、フィードバックには文字列、`MessagePort` にはオブジェクトを渡します。デフォルトでは、各エージェントは独自の[メモリー空間](/ja/docs/Web/JavaScript/Reference/Execution_model#agent_execution_model)を持ちます。そのため、あるヒープから別のヒープにオブジェクトを送信すると、送信先のヒープにそのコピーが作成されます。このコピーには[構造化複製アルゴリズム](/ja/docs/Web/API/Web_Workers_API/Structured_clone_algorithm)が使われますが、このアルゴリズムが対応するデータ型は決まっています。対応していないオブジェクトをコピーしようとすると、{{domxref("DOMException")}} が発生します。

![HTML ページとワーカーという 2 つのエージェントが、それぞれ 1 つのオブジェクトを含むヒープを持っています。postMessage() とラベルの付いた矢印が、ページのヒープ内のオブジェクトからワーカーのヒープ内のオブジェクトへ向かっています。](message-copy-diagram.svg)

オブジェクトをコピーすると、送信側と受信側は、互いに影響を与えずにオブジェクトを個別に操作できます。一方で、オブジェクトは受信側のスコープで再構築されるため、次のような問題があります。

- 元の作成者に紐づいていないため、{{domxref("MessagePort")}} は機能しません（実際、[シリアライズ可能なオブジェクト](/ja/docs/Web/API/Web_Workers_API/Structured_clone_algorithm#対応している型)の一覧に `MessagePort` はありません）。
- 同じデータのコピーが 2 つ存在するため、メモリー使用量が増加します。

これらの問題を解決するには、オブジェクトをコピーする代わりに _転送_ します。オブジェクトの転送では、送信先側でオブジェクトを構築する際に少し異なるアルゴリズムを使い、送信元側ではオブジェクトを _切り離された_ 状態にします。送信元のオブジェクト自体は残りますが、転送されたリソースは送信先側の新しいオブジェクトから利用できるようになります。

![HTML ページとワーカーがそれぞれヒープを持っています。ページのヒープ内にある元のオブジェクトは灰色で破線の枠が付き、「切り離された」とラベル付けされています。「転送」とラベルの付いた矢印が、ワーカーのヒープ内にある緑色のオブジェクトを指しています。](message-transfer-diagram.svg)

オブジェクトを転送するには、コピーする場合と同様に、そのオブジェクト（またはそのオブジェクトを含む別のオブジェクト）を `postMessage()` に渡します。`postMessage()` の第二引数には、コピーではなく転送するメッセージ内のオブジェクトのリストを渡します。これが、数当てゲームにある次の行の意味です。

```js
worker.postMessage({ hereIsYourPort: port2 }, [port2]);
```

オブジェクト全体 `{ hereIsYourPort: port2 }` は通常どおりコピーされ、両方のエージェントで使用できます。ただし、送信側では変数に代入されないため、送信側のオブジェクトはすぐに破棄されます。`port2` のリソースはワーカーエージェント内の新しいオブジェクトに引き継がれ、送信元のインスタンスは切り離された状態になります。切り離されたときの動作はオブジェクトの種類によって異なりますが、一般に操作はエラーを発生させるか、何もしません。`MessagePort` の場合、元のオブジェクトはもう一方のポートとの接続を失います。

`MessagePort` 以外に広く使われている転送可能なオブジェクトとして、{{jsxref("ArrayBuffer")}} があります。`ArrayBuffer` はコピーも転送もできます。コピーすると、送信側と受信側はそれぞれ独立したコピーを持つため、一方で変更しても他方には影響しません。転送した場合は、再び _切り離された_ 状態になります。切り離された配列バッファーはオブジェクトとしては残りますが、基になるメモリーにはアクセスできなくなります。具体的には次のようになります。

- {{jsxref("ArrayBuffer/byteLength", "byteLength")}} が `0` になります（バッファーと、関連付けられた型付き配列ビューの両方で）。
- {{jsxref("ArrayBuffer/resize", "resize()")}} や {{jsxref("ArrayBuffer/slice", "slice()")}} などのメソッドを呼び出すと、{{jsxref("TypeError")}} が発生します。関連付けられた型付き配列ビューのメソッドも `TypeError` を発生させます。

{{jsxref("ArrayBuffer/detached", "detached")}} プロパティで、`ArrayBuffer` が切り離されているかどうかを確認できます。

純粋な JavaScript でも、{{jsxref("ArrayBuffer/transfer", "transfer()")}} または {{jsxref("ArrayBuffer/transferToFixedLength", "transferToFixedLength()")}} メソッドを使って、ある `ArrayBuffer` から別の `ArrayBuffer` にメモリーの所有権を移すことができます。

```js
const buffer1 = new ArrayBuffer(1024);
console.log(buffer1.detached); // false
console.log(buffer1.byteLength); // 1024

const buffer2 = buffer1.transfer();
console.log(buffer1.detached); // true
console.log(buffer1.byteLength); // 0
console.log(buffer2.byteLength); // 1024
```

## SharedArrayBuffer によるメモリーの共有

コピーや転送のほかに、データを渡す 3 つ目の方法として _共有_ があります。共有では、双方が基になるメモリーを共有するオブジェクトを保持します。メモリー共有ができるのは {{jsxref("SharedArrayBuffer")}} オブジェクトだけです。送信側と受信側は別々の `SharedArrayBuffer` オブジェクトのインスタンスを保持しますが、それぞれが同じメモリー領域へのポインターを表すため、一方での変更はもう一方からも見えます。

![HTML ページとワーカーがそれぞれ、SharedArrayBuffer オブジェクトを含むヒープを持っています。「共有」とラベルの付いた破線の両矢印がオブジェクトを結び、両者が同じ基になるメモリーを参照していることを示しています。](message-sharing-diagram.svg)

### 共有メモリーの有効化

メモリーの共有自体に危険性があるわけではありません。しかし、高精度のクロックを実装できるようになるため（詳細は説明しません）、[Spectre](<https://en.wikipedia.org/wiki/Spectre_(security_vulnerability)>)<sup>(英語)</sup> 攻撃を可能にすることが明らかになりました。これを受けて、ブラウザーは[クロスオリジン分離された](/ja/docs/Web/API/Window/crossOriginIsolated)ウェブサイトに限って共有メモリーへのアクセスを許可しています。

> [!NOTE]
> このチュートリアルで Node.js を使用している場合（つまり、これまでの例を Node.js 固有の API に合わせて変更している場合）、共有メモリーはデフォルトで利用できるため、この節は読み飛ばせます。

ローカル HTTP サーバーでこれらの例を試す場合は、たとえば次のヘッダーを送信して、ウェブサイトをクロスオリジン分離された状態にする必要があります。

```http
Cross-Origin-Embedder-Policy: require-corp
Cross-Origin-Opener-Policy: same-origin
```

この設定後、次のように確認して共有メモリーが有効になっているか確認できます。

```js
console.log(window.crossOriginIsolated); // true
console.log("SharedArrayBuffer" in window); // true
```

これでメモリーを共有できますが、共有できるのは[エージェントクラスター](/ja/docs/Web/JavaScript/Reference/Execution_model#agent_clusters_and_memory_sharing)内に限られます。メッセージチャネルがあっても、同じクラスターに属さないエージェントとはメモリーを共有できません。ウィンドウとその専用ワーカーは同じクラスターに属するため、ここでの例は問題なく動作します。

### 共有バッファーの使用

`SharedArrayBuffer` (SAB) インターフェイスは、ほとんどの点で `ArrayBuffer` と同じです。`SharedArrayBuffer` を構築すると、指定したバイト数が割り当てられます。

```js
const sab = new SharedArrayBuffer(1024);
```

{{jsxref("Int8Array")}} などの[ビュー](/ja/docs/Web/JavaScript/Guide/Typed_arrays#views)を構築して、メモリーの内容を読み書きできます。

```js
const int8 = new Int8Array(sab);
int8[0] = 63;
```

SAB の[スライス](/ja/docs/Web/JavaScript/Reference/Global_Objects/SharedArrayBuffer/slice)を作成すると、新しい共有メモリー領域が割り当てられ、内容がコピーされます。

```js
const sab2 = sab.slice();
// sab 全体をコピー
const int82 = new Int8Array(sab2);
console.log(int82[0]); // 63
```

`SharedArrayBuffer` と `ArrayBuffer` には、もちろんメモリー共有の動作以外にもいくつか違いがあります。

- サイズ変更可能な SAB は _拡張_ のみできますが、通常のサイズ変更可能なバッファーは拡張と縮小の両方ができます。
- SAB は転送したり、切り離したりできません。

サイズ変更可能または拡張可能な SAB を作成するには、拡張可能な最大バイト数を指定する `maxByteLength` オプションを渡します。その後、[`grow()`](/ja/docs/Web/JavaScript/Reference/Global_Objects/SharedArrayBuffer/grow) を使用できます。

```js
const sabResizable = new SharedArrayBuffer(1024, { maxByteLength: 2048 });
console.log(sabResizable.byteLength); // 1024

sabResizable.grow(2000);
console.log(sabResizable.byteLength); // 2000
```

### SharedArrayBuffer の送信

`SharedArrayBuffer` オブジェクトは `postMessage()` に渡すと常に共有されます（セキュリティ要件を満たしている場合）。追加のオプションは必要ありません。双方がこのメモリー領域を変更でき、相手側の変更も確認できます。`SharedArrayBuffer` のビューを直接渡すこともできます。この場合、ビューと `buffer` オブジェクトはどちらもコピーされますが、基になるメモリー領域は共有されたままです。

以下の例では、メッセージポートとともに `main.js` と `worker.js` の間でバッファーを共有します。`main.js` の次の行を置き換えてください。

```js
worker.postMessage({ hereIsYourPort: port2 }, [port2]);
```

次のようにします。

```js
const sab = new SharedArrayBuffer(1024);
worker.postMessage({ hereIsYourPort: port2, andHereIsOurSAB: sab }, [port2]);
```

また、`worker.js` の最初の受信コードを次のように置き換えてください。

```js
const { port, sab } = await new Promise((resolve, reject) => {
  self.addEventListener(
    "message",
    (e) => {
      const port = e.data.hereIsYourPort;
      if (!(port instanceof MessagePort)) {
        reject(new Error("専用ポートが必要です"));
        return;
      }
      const sab = e.data.andHereIsOurSAB;
      if (!(sab instanceof SharedArrayBuffer)) {
        reject(new Error("共有配列バッファーが必要です"));
        return;
      }
      resolve({ port, sab });
    },
    { once: true },
  );
});
```

この設定が機能することを確かめるには、メッセージを使って簡単な書き込みと読み取りを連携させてみてください。ワーカーはすぐに `SharedArrayBuffer` を更新し、メインスレッドにメッセージを送信します。メインスレッドはそのメッセージを受信して、新しい値を読み取ります。より効率的な通信方法については後で説明します。

```js
// -- main.js --
const int8 = new Int8Array(sab);

port1.addEventListener("message", (e) => {
  console.log(int8[0]); // 63
});
```

```js
// -- worker.js --
const int8 = new Int8Array(sab);
int8[0] = 63;
port.postMessage("メモリーを変更しました。確認してください");
```

## Atomics を使った共有メモリーへのアクセス

上の例では、メッセージを使って次の順序を保証しています。

1. ワーカーがメモリーに書き込む
2. ワーカーがメッセージを送信する
3. メインエージェントがメッセージを受信し、イベントリスナーを実行する
4. メインエージェントがメモリーを読み取る

イベントベースの連携には、イベントが非同期であるという問題があります。手順 2 から 3 までの時間は、ブラウザーのイベントループに左右されます。この場合、共有メモリーに頼らず、値をやり取りするだけでもよいでしょう。共有メモリーの利点は、ジョブキューをほかの非同期タスクに譲らずに、（ほとんどの場合）同期的に通信できることです。

単一のエージェント内では、[実行完了まで処理する](/ja/docs/Web/JavaScript/Reference/Execution_model#run-to-completion)という意味論により、複数の同期ジョブの効果が適切な順序で反映されます。

```js
const promise = Promise.resolve();
let i = 0;
promise.then(() => {
  i += 1;
  console.log(i);
});
promise.then(() => {
  i += 1;
  console.log(i);
});
```

この場合、全体の順序は常に `i += 1; console.log(i); i += 1; console.log(i);` となり、`i += 1; i += 1; console.log(i); console.log(i);` になることはありません。

同期ジョブが異なるエージェントに属する場合、このような保証はありません。次の例では、ワーカーはメインエージェントに `"開始"` メッセージを送信すると、すぐにループ内で共有整数をインクリメントし始めます。メインエージェントはメッセージを受信すると、同時に同じループを実行します。ワーカーが完了すると `"完了"` メッセージを送り、メインエージェントは最終値をログに出力します。

```js
// -- main.js --
const i = new Int32Array(sab, 0, 1);

port1.addEventListener("message", ({ data }) => {
  if (data === "開始") {
    for (let n = 0; n < 10_000_000; n++) {
      i[0] += 1;
    }
  } else if (data === "完了") {
    console.log(i[0]); // 通常は 20000000 未満
  }
});
```

```js
// -- worker.js --
const i = new Int32Array(sab, 0, 1);

port.postMessage("開始");
for (let n = 0; n < 10_000_000; n++) {
  i[0] += 1;
}
port.postMessage("完了");
```

ポートへのメッセージは順番どおりに配信されるため、`"完了"` のハンドラーはメインエージェント自身のループが完了した後に必ず実行されます。したがって、値がログに出力される時点で両方のエージェントがカウントを完了しています。それでも、出力される値はおそらく `20000000` より小さく、実行ごとに異なります。これは `i[0] += 1` が単一の手順ではないためです。この演算は `i[0]` を読み取り、1 を加算して、結果を書き戻します。少なくとも 2 通りの順序が考えられます。インクリメントが失われない最初の順序は次のとおりです。

1. `main.js` が `i[0]` を `currentI` として読み取る
2. `main.js` が `i[0] = currentI + 1` を書き込む
3. `worker.js` が `i[0]` を `currentI + 1` として読み取る
4. `worker.js` が `i[0] = currentI + 2` を書き込む

インクリメントが失われる 2 つ目の順序は次のとおりです。

1. `main.js` が `i[0]` を `currentI` として読み取る
2. `worker.js` が `i[0]` を `currentI` として読み取る
3. `main.js` が `i[0] = currentI + 1` を書き込む
4. `worker.js` が `i[0] = currentI + 1` を書き込む

この問題を解決するには、エージェント間で実行順序を保証する仕組みが必要です。`main.js` の文が完了してその効果が確認できるまで `worker.js` の文を実行させないようにし、その逆も同様にします。{{jsxref("Atomics")}} 名前空間のメソッドを使うと、これを実現できます。

### 読み取りと書き込み

最も基本的な `Atomics` プリミティブは {{jsxref("Atomics.load()")}} と {{jsxref("Atomics.store()")}} で、それぞれ特定のインデックスの読み取りと書き込みを行います。`Uint8ClampedArray` を除く、符号付きまたは符号なしのあらゆる整数配列で使用できます。

インデックスを使った読み書きの構文には、書き込みの効果がほかのエージェントにすぐ観測されるとは限らないという問題があります。次のインデックスを使った読み書きを考えてみましょう。

```js
// -- main.js --
const a = new Int32Array(sab);
a[0] = 63;
console.log("メイン:", a[1]);
```

```js
// -- worker.js --
const a = new Int32Array(sab);
a[1] = 15;
console.log("ワーカー:", a[0]);
```

理論上、各エージェントがコードを順番どおりに実行する限り、操作がどのような順序になっても、少なくとも 1 つのログは `0` 以外になるはずです（`a[0] = 63` が `console.log(a[1])` より前、かつ `a[1] = 15` が `console.log(a[0])` より前という条件で、4 つの文のあらゆる順序を列挙してみてください）。しかし実際には、両方のログが `0` を出力することがあります。これは次の順序で起こる可能性があります。

1. `main.js` が `a[1]` を `0` として読み取る。
2. `worker.js` が `a[0]` を `0` として読み取る。
3. `main.js` が `a[0] = 63` を書き込む。
4. `worker.js` が `a[1] = 15` を書き込む。
5. `main.js` と `worker.js` が、それぞれすでに取得済みの `a[1]` と `a[0]` の値を使って `console.log` を実行する。

ソースコードの後半にある `a[1]` と `a[0]` を読み取る式が、`a[0] = 63` と `a[1] = 15` の文より前に実行されるよう並べ替えられている点に注目してください。この種の命令の並べ替えは、連続するメモリー操作を最適化するため、JavaScript コンパイラーと CPU の両方で起こることがあります。単一のエージェント内では、この並べ替えによって期待される逐次実行の保証が損なわれることはありません。たとえば `main.js` では、`a[0] = 63` による書き込みを読み返すことがないため、`a[1]` の読み取りの後に並べ替えても問題ありません。しかし、複数のエージェントがあると問題になります。

`Atomics.load()` と `Atomics.store()` を使うと、コンパイラーと CPU に対してこのような並べ替えを禁止し、メモリーの読み書きの順序を JavaScript コードの実行順序と一致させるよう明示できます。

```js
// -- main.js --
const a = new Int32Array(sab);
Atomics.store(a, 0, 63);
console.log("メイン:", Atomics.load(a, 1));
```

```js
// -- worker.js --
const a = new Int32Array(sab);
Atomics.store(a, 1, 15);
console.log("ワーカー:", Atomics.load(a, 0));
```

この場合も、たとえばメイン側の `load` がワーカー側の `store` より先に行われたために、どちらか一方のログが `0` になることはあります。しかし、両方が `0` になることはありません。

> [!NOTE]
> さらに進んで、両方の新しい値が確実に観測されるようにするには、`Atomics.load()` の呼び出し前に両方のエージェントを[待機](#待機と通知)させる必要があります。たとえば、`while (Atomics.load(a, 1) === 0);` ループを使用します。

さらに、アトミックな load/store 操作は、ほかの _非アトミック_ な読み書き操作に部分的な順序を確立します。具体的には、エージェント A が `Atomics.store()` を実行し、その後エージェント B が `Atomics.load()` で同じ値を読み取った場合、アトミックな store より前に A が実行したすべての非アトミックな書き込みは、アトミックな load より後に B が行うすべての非アトミックな読み取りからも観測できるようになります。これは、`message` イベントと同様に、2 つのスレッド間に「同期点」を作ります。例を示します。

```js
// -- main.js --
a[0] = 63;
// a[1] に「準備完了」フラグを設定（初期値は 1 以外と想定）
Atomics.store(a, 1, 1);
```

```js
// -- worker.js --
// a[1] に「準備完了」フラグが設定されるまでループ
while (Atomics.load(a, 1) !== 1);
console.log(a[0]); // 63
```

> [!NOTE]
> 単一のエージェントでは、`worker.js` のコードは間違いなくバグになります。ループ内で値を更新していないのに、`a[1]` が変化することはないからです。同期的な無限ループの多くは、共有メモリーがあって初めて意味を持ちます。
>
> [待機と通知](#待機と通知)では、このコードをもう少し効率的にし、バグらしく見えないようにする方法を説明します。

可能な順序は次のとおりです。

1. `main.js` が `a[0] = 63` を書き込みます。`a[1]` の値がまだ適切でないため、`worker.js` は `while` ループを続けます。
2. `main.js` が `a[1]` に `1` を格納します。
3. `worker.js` が新しい `a[1]` の値を読み込み、`while` ループを終了します。
4. `worker.js` が `a[0]` を `63` として読み取ります。

store/load の組み合わせにより、手順 1 から 4 までの順序を確立できました。そのため、アトミック操作を使わなくても、`worker.js` は `main.js` が書き込んだ `a[0]` の新しい値を観測できます。

### アトミック更新

次の一連の操作は、いくつかの[複合代入](/ja/docs/Web/JavaScript/Reference/Operators#assignment_operators)演算子を直接置き換えるものです。すでに示したとおり、`+=` 演算子はアトミックではありません。読み取りと書き込みの間にほかの命令が実行されることがあり、最後の書き込みで期待した値が書き込まれない場合があります。これを解決するには、{{jsxref("Atomics.add()")}} に置き換えます。

```js
// -- main.js --
const i = new Int32Array(sab, 0, 1);

port1.addEventListener("message", ({ data }) => {
  if (data === "開始") {
    for (let n = 0; n < 10_000_000; n++) {
      Atomics.add(i, 0, 1);
    }
  } else if (data === "完了") {
    console.log(i[0]); // 必ず 20000000
  }
});
```

```js
// -- worker.js --
const i = new Int32Array(sab, 0, 1);

port.postMessage("開始");
for (let n = 0; n < 10_000_000; n++) {
  Atomics.add(i, 0, 1);
}
port.postMessage("完了");
```

前のデータ競合の例との違いは、両方の `i[0] += 1` 文を `Atomics.add(i, 0, 1)` に置き換えたことだけです。これにより、`load`/`store` と同じ「逐次一貫性」の保証が得られるだけでなく、読み取り・変更・書き込みの各処理もアトミックであることが保証されます。そのため、自由な順序で実行されても、互いに割り込まない 2 つのアトミックブロックができます。

1. アトミックブロック:
   1. `main.js` が `i[0]` を `currentI` として読み取る
   2. `main.js` が `i[0] = currentI + 1` を書き込む
2. アトミックブロック:
   1. `worker.js` が `i[0]` を `currentI + 1` として読み取る
   2. `worker.js` が `i[0] = currentI + 2` を書き込む

ほかにも、いくつかの複合代入演算子に対応する `Atomics` メソッドがあります。

| 演算子                                                                     | メソッド                    |
| -------------------------------------------------------------------------- | --------------------------- |
| [`+=`](/ja/docs/Web/JavaScript/Reference/Operators/Addition_assignment)    | {{jsxref("Atomics.add()")}} |
| [`-=`](/ja/docs/Web/JavaScript/Reference/Operators/Subtraction_assignment) | {{jsxref("Atomics.sub()")}} |
| [`&=`](/ja/docs/Web/JavaScript/Reference/Operators/Bitwise_AND_assignment) | {{jsxref("Atomics.and()")}} |
| [`\|=`](/ja/docs/Web/JavaScript/Reference/Operators/Bitwise_OR_assignment) | {{jsxref("Atomics.or()")}}  |
| [`^=`](/ja/docs/Web/JavaScript/Reference/Operators/Bitwise_XOR_assignment) | {{jsxref("Atomics.xor()")}} |

上記のどのメソッドにも対応しない操作では、汎用の {{jsxref("Atomics.compareExchange()")}} メソッドを使うこともできます。このメソッドは、次の一連の処理の代わりになります。

```js
const oldValue = array[index];
if (oldValue === expectedValue) {
  array[index] = newValue;
}
return oldValue;
```

たとえば、`array[index] *= multiplier` という操作は、次のようにしてアトミックにできます。

```js
function atomicMultiply(array, index, multiplier) {
  let oldValue = Atomics.load(array, index);

  while (true) {
    const observed = Atomics.compareExchange(
      array,
      index,
      oldValue,
      oldValue * multiplier,
    );

    if (observed === oldValue) {
      return oldValue;
    }

    oldValue = observed;
  }
}
```

この関数はループ内で処理を繰り返します。アトミックブロックの実行時にそのインデックスの値がまだ `oldValue` であることを条件に、毎回 `oldValue * multiplier` の書き込みを試みます。値が変わっていた場合は、新しい `oldValue` を使って再試行します。

無条件の交換を行う {{jsxref("Atomics.exchange()")}} メソッドもあります。このメソッドは次の一連の処理の代わりになります。

```js
const oldValue = array[index];
array[index] = newValue;
return oldValue;
```

メモリーをリセットすると同時に、リセット時点の値を取得したい場合にこのメソッドを使います。たとえば、クロックに使用できます。

```js
// -- worker.js --
while (true) {
  Atomics.add(a, 0, 1);
}
```

```js
// -- main.js --
const ticksSinceLastCheck = Atomics.exchange(a, 0, 0);
// ticksSinceLastCheck に worker のループ回数を記録
```

これを `load` と `store` の操作に分けると、その間にワーカーが別の `add` を実行した場合、その加算が気づかれないまま失われることがあります。

## 待機と通知

上の例では、エージェントが別のエージェントの処理完了を待つときに、`while (Atomics.load(a, 1) !== 1);` のような無限ループを使っています。これは[ビジーウェイト](https://en.wikipedia.org/wiki/Busy_waiting)<sup>(英語)</sup>と呼ばれます。基本的に、別のスレッドが期待する値を書き込むまで、スレッド全体がほかのジョブを実行できないようにします。`while` ループ内で {{jsxref("Atomics.pause()")}} を呼び出すと、少し効率を高められます。このメソッドは、実際に計算せず待機していることを CPU に伝えて、ほかのスレッドにすぐ処理を譲らずに CPU リソースの割り当てを減らすよう促す場合があります。

```js
// -- worker.js --
while (Atomics.load(a, 1) !== 1) {
  Atomics.pause();
}
```

また、同期処理を維持したまま、明示的な通知ベースのシステムに変更することもできます。{{jsxref("Atomics.wait()")}} と {{jsxref("Atomics.notify()")}} を使うと、待機側のスレッドが値を繰り返し確認する必要はなくなり、書き込み側のスレッドが書き込み完了時に通知できます。

> [!NOTE]
> 先ほど紹介したメソッドとは異なり、`wait()`、`waitAsync()`、`notify()` が操作できるのは `Int32Array` と `BigInt64Array` のビューだけです。

この例では、`a[1] === 0` の場合、`worker.js` のスレッドは停止します。

```js
// -- worker.js --
Atomics.wait(a, 1, 0);
console.log(a[0]);
```

別のスレッド（この例では `main.js`）から通知されるまで停止したままです。

```js
// -- main.js --
a[0] = 63;
Atomics.store(a, 1, 1);
Atomics.notify(a, 1);
```

重要な点をいくつか挙げます。

- `Atomics.wait()` も、スレッドがほかのジョブを実行するのを妨げます。ウェブではメインスレッドをブロックできないため、メインスレッド上で `Atomics.wait()` を呼び出すとエラーが発生します。
- `Atomics.wait()` は通知を受け取ると、`a[1]` が実際に変化したかどうかにかかわらず復帰します。
- 初期値を確認することを除けば、`store` と `wait` が操作するメモリーインデックスは任意です。実際にその値が何を表しているかは関係ありません。このインデックスは、待機中のエージェントのリストを識別する ID として機能します。初期フラグを確認することで、ワーカーの `wait` が `notify` の呼び出しより後になった場合でも、永遠にスリープするのではなくすぐに `wait` から復帰できます。そのため、`notify` を呼び出す直前に `a[1]` を `1`（この例では「準備完了」を表す）に設定してください。この値を `1` にするのはそのときだけにします。

`timeout` も指定できます。指定した時間が経過すると、通知を受け取っていなくてもスレッドは再開します。

```js
// -- worker.js --
const result = Atomics.wait(a, 1, 0, 100); // 約 100 ミリ秒待機
if (result === "timed-out") {
  // 再度待機するか、エラーを発生させるか決定
  // 非同期の待機に切り替えるか
} else {
  // "not-equal": a[1] がすでに「準備完了」
  // "ok": 別のスレッドから通知
  console.log(a[0]);
}
```

{{jsxref("Atomics.waitAsync()")}} メソッドは `wait()` と同じ機能を Promise の形式で提供するため、その間にほかの非同期ジョブを実行できます。

```js
// -- main.js --
const result = Atomics.waitAsync(a, 1, 0, 100); // 約 100 ミリ秒待機
if (!result.async) {
  // すでに準備完了
  // （注: timeout が 0 ではないため、result.value は常に "not-equal"）
  console.log(a[0]);
} else {
  const resultValue = await result.value;
  if (resultValue === "ok") {
    console.log(a[0]);
  } else {
    // ここでは resultValue が "timed-out" なので、処理を決定
  }
}
```

3 つの待機方法がもたらす影響を慎重に検討してください。

- ビジーウェイトは CPU を譲らずにスレッドをブロックします。待機が終わると、[コンテキストスイッチ](https://en.wikipedia.org/wiki/Context_switch)<sup>(英語)</sup>をせずに CPU がすぐ処理を再開できます。しかしループ中はこのコアを占有し、ほかのジョブを実行できません（ただし、現在のスレッドが CPU を長時間使用した場合、オペレーティングシステムが別のスレッドをスケジューリングすることがあります）。2 回のコンテキストスイッチにかかる時間よりも短い、ごく短時間の待機が予想される場合に、最も高速な方法です。
- 同期的な `Atomics.wait()` はスレッドをブロックしますが、CPU を譲ります。CPU コアはほかのスレッドを実行でき、このスレッドが再開するときにコンテキストスイッチが必要になる場合があります。待機が 2 回のコンテキストスイッチより長くなると予想され、その間にほかのスレッドへ CPU を使わせたほうがよいものの、コードを同期的に保ちたい場合に最も効率的な方法です。
- 非同期の `Atomics.waitAsync()` は通常の Promise の意味論を使用します。完了を待つコードはエージェント内の別のジョブとして戻りますが、同じスレッド内のほかのコードは実行を続けます。ページを描画し、ユーザー操作に応答する必要があるメインスレッドなど、待機中も同じくらい重要なジョブを進める必要がある場合に便利です。

## 共有メモリーの有用なパターン

マルチスレッド処理の性能と正しさを確保するために使われる、一般的な技法や概念をいくつか見ていきましょう。

共有メモリーのプロトコルでは、次の問いに答える必要があります。

- メモリーの各部分にアクセスできるのは誰か。
- ほかのスレッドの操作に割り込まれず、一緒に実行する必要がある操作はどれか。
- エージェントは、データが読み取り可能な状態か、上書きしても安全な状態かをどうやって知るのか。
- エージェントが単独で処理するとき、プロトコルにはどれほどの処理が必要か。また、多数のエージェントがアクセスを競合するとどうなるか。

### ロックとミューテックス

[_ロック_](<https://en.wikipedia.org/wiki/Lock_(computer_science)>)<sup>(英語)</sup>は、「相互排他」を意味する _ミューテックス_ とも呼ばれ、あるスレッドが特定のリソースにアクセスしている間、ほかのスレッドが同じリソースにアクセスできないようにする仕組みです。各スレッドは保護対象のデータにアクセスする前にロックを取得し、アクセス後に解放します。取得と解放の間のコードは _クリティカルセクション_ と呼ばれます。

> [!NOTE]
> [_futex_](https://en.wikipedia.org/wiki/Futex)<sup>(英語)</sup> は「高速ユーザー空間ミューテックス」の略ですが、少し紛らわしいことに、ミューテックスそのものではありません。ミューテックスの実装に使える待機メカニズムです。JavaScript に組み込まれている待機メカニズムは futex だけで、`Atomics.wait()`/`Atomics.waitAsync()` と `Atomics.notify()` が提供します。ここでのミューテックスの例も、このメカニズムを基にしています。

ミューテックスは単なるプロトコルであり、ほかのスレッドがメモリーにアクセスすることを物理的に防ぐわけではありません。プロトコルが守られている限り、異なるスレッドのクリティカルセクションが重なることはありません。そのため、個々の読み書きをアトミックにせずに、一連の操作全体を保護できます。

たとえば、ロックと値を格納する領域を持つバッファーを作成します。このプロトコルでは、参加する各エージェントが `Int32Array` ビューを作成します。最初の要素はロックを表し（`1` はロック解除、`0` はロック中）、2 つ目の要素には保護するデータを格納します。

```js
const sab = new SharedArrayBuffer(8);
const shared = new Int32Array(sab);
shared[0] = 1;
```

参加エージェントの 1 つで、このプロトコルを次のように実装できます。エージェントがロックを取得するために `lock()` を呼び出すと、次の処理が行われます。

- `Atomics.compareExchange()` を呼び出し、最初の要素が現在 `1`（利用可能）の場合に限り、`0`（ロック中）に変更しようとします。
- 失敗した場合、つまり、別のエージェントがロックを保持しているためにすでに `0` の場合は、ロックがまだ `0` であれば `Atomics.wait()` によって呼び出し元をスリープさせます（`compareExchange()` と `wait()` の間にロックが解放されている場合もあります）。
- 現在ロックを保持しているエージェントが `unlock()` を呼び出すと、ロック要素を `1` に戻すとともに、`Atomics.notify()` でキュー内の最も早く待機を始めたエージェントを起こします。
- 起きたエージェントは再びロックの取得を試みます。しかし、新たに参加したエージェントが先にロックを取得した場合（たとえば、解放したエージェントがすぐに `lock()` を再度呼び出した場合）は、まだ失敗することがあります。その場合、このエージェントは `while()` ループによって再びスリープします。
- ロックの取得に成功したときだけ、ループを抜けます。

```js
function lock() {
  while (Atomics.compareExchange(shared, 0, 1, 0) !== 1) {
    Atomics.wait(shared, 0, 0);
  }
}

function unlock() {
  Atomics.store(shared, 0, 1);
  Atomics.notify(shared, 0, 1);
}
```

ロックとロック解除の組み合わせは次のように呼び出します。クリティカルセクションは {{jsxref("Statements/try...catch", "try...finally")}} ブロックで囲み、`finally` 内で `unlock()` を呼び出す必要があります。これにより、クリティカルセクションで例外が発生してもロックが解放されます。

```js
lock();
try {
  shared[1] *= 2;
  shared[1] += 1;
} finally {
  unlock();
}
```

クリティカルセクションでは通常のインデックスによる読み書きを使っていますが、`lock()`/`unlock()` 内のアトミック操作が逐次一貫性のある順序を確立するため、ほかのエージェントが古い値を観測することはありません。

共有データ全体を 1 つのミューテックスで保護するのは、分かりやすい出発点ですが、保護された処理がすべて直列化されます。エージェントが互いに独立した領域を操作できる場合は、それぞれの領域に個別のロックを設けるか、各領域の書き込み担当を 1 つのエージェントに割り当てることで、より高い並行性を実現できます。

この単純なミューテックスには、改善できる点がいくつかあります。

- エージェントが実際には保持していないロックに対して、誤って `unlock()` を呼び出した場合はどうするか。
  - : 論理値フラグをエージェントごとの一意な ID に置き換えると解決できます。ロック内の ID がエージェントの ID と一致する場合に限り、`unlock()` が処理を続けるようにします。
- エージェントがすでにロックを保持しているときに、誤って `lock()` を呼び出した場合（これは _再入_ と呼ばれます）はどうするか。エージェントは自分自身を無期限に待つことになり、ロックを待つほかのエージェントも取得できなくなります。
  - : ロック内の所有者 ID が現在の ID と一致しない場合に限り、`lock()` が待機するようにすれば解決できます。

    > [!NOTE]
    > 再入は、ネストした関数呼び出しでよく見られます。たとえば、クリティカルセクションから、同じロックを使って別のクリティカルセクションを設定しようとする関数を呼び出す場合です。ロックが非再入型（この仕組みを実装していない）なら、各エージェントはクリティカルセクションが再入されないようにする必要があります。

- ロックに再入したエージェントが `unlock()` を呼び出した場合はどうするか。ロックを保持したままにする必要がある別の `lock()` 呼び出しが残っているにもかかわらず、ロックが早く解放されてしまいます。
  - : `lock()` のたびに増加し、`unlock()` のたびに減少するカウンターを追加する必要があります。カウンターが 0 になったときだけ、実際にロックを解放します。
- 待機中のエージェントが常に新たな参加者に負け、ロックを取得できない場合はどうするか。
  - : 新たな参加者が列に割り込まないようにするスケジューリングの仕組みが必要です。

### スピンロック

上の例では、ロックを待つエージェントはスリープし、別のエージェントが `unlock()` で通知する必要があります。競合が激しい場合、ロックをすぐに取得できない可能性があるため、CPU をロックを必要としないほかのプロセスに譲るのが最適であり、この方法は効率的です。しかし、競合が少ない場合は、待機中に CPU を占有するのに比べて、スレッドを CPU に割り当てたり外したりするスケジューリングのオーバーヘッドが増えます。

_スピンロック_ は、ロックを競うエージェントをスリープさせず、ビジーウェイトを使用します。先ほどのミューテックスをスピンロックにするには、その関数を次のように置き換えます。

```js
function lock() {
  while (Atomics.compareExchange(shared, 0, 1, 0) !== 1) {
    Atomics.pause();
  }
}

function unlock() {
  Atomics.store(shared, 0, 1);
}
```

ここでの `Atomics.pause()` は CPU に対する性能上のヒントにすぎません。削除しても機能は変わりません。

> [!WARNING]
> メインスレッドでスピンロックを使うとページ全体がフリーズするため、お勧めしません。一般に、慎重に設計しない限り、スピンロックは通常の待機より実際に高性能とは限りません。

コードを書く時点では、競合が激しいか少ないかを判断できないこともあります。同じコードが、競合相手が 2 つしかなくビジーウェイトのほうが効率的な場合にも、競合相手が 1,000 もあり通常の待機が必要な場合にも実行されるかもしれません。その場合は、まず少しの間（たとえば 10 回）ループし、まだロックを取得できなければ `Atomics.wait()` を呼び出すという、ハイブリッドな方法を使えます。{{jsxref("Atomics.pause()")}} のページに例があります。

### セマフォ

ミューテックスでは一度に 1 つのエージェントだけがリソースにアクセスできます。一方、[_セマフォ_](<https://en.wikipedia.org/wiki/Semaphore_(programming)>)<sup>(英語)</sup>ではこれを一般化し、指定した数までのエージェントが同時にアクセスできるようにします。

これを実装するために、共有メモリーは利用可能な _許可数_ を保持します。許可を取得すると数が減り、解放すると増えます。許可が残っていない場合、エージェントは待機します。

```js
const sab = new SharedArrayBuffer(4);
const permits = new Int32Array(sab);
permits[0] = 3;
```

各ワーカーは、そのバッファーの独自のビューを作成し、次の関数を使います。

```js
const permits = new Int32Array(sab);

function acquire() {
  while (true) {
    const available = Atomics.load(permits, 0);
    if (available === 0) {
      Atomics.wait(permits, 0, 0);
    } else if (
      Atomics.compareExchange(permits, 0, available, available - 1) ===
      available
    ) {
      return;
    }
  }
}

function release() {
  Atomics.add(permits, 0, 1);
  Atomics.notify(permits, 0, 1);
}

acquire();
try {
  // 1 つの許可が必要なタスクを実行
} finally {
  release();
}
```

許可の最大数を `1` にすると、ミューテックスの例とほぼ同じコードになることに気づくかもしれません。実際、ここでの単純なミューテックスは _バイナリーセマフォ_（許可数が最大 1）にすぎません。

複数の許可を持つセマフォ（_カウンティングセマフォ_ と呼ばれます）でも、複数のエージェントが同じリソースに同時にアクセスしようとすると、やはり問題が起きます。セマフォの目的は、限られたリソースプール（たとえば、利用可能なバッファーが 4 つしかない場合）へのアクセスを調整することです。複数のエージェントが同時に同じリソースにアクセスしないようにするには、これらのリソースをエージェントに割り当てる別の仕組みが必要です。

### デッドロックの回避

_デッドロック_ は、エージェント同士が循環して互いを待ち、どのエージェントも処理を進められなくなる状態です。たとえば、次のような場合です。

1. エージェント A がロック X を取得する。
2. エージェント B がロック Y を取得する。
3. エージェント A は X を保持したまま、Y の取得を待つ。
4. エージェント B は Y を保持したまま、X の取得を待つ。

```js
// -- a.js --
lockX.lock();
try {
  lockY.lock(); // b.js で lockY.unlock() が呼び出されるのを待機
  try {
    // 両方のロックが必要な処理を実行
  } finally {
    lockY.unlock();
  }
} finally {
  lockX.unlock();
}
```

```js
// -- b.js --
lockY.lock();
try {
  lockX.lock(); // a.js で lockX.unlock() が呼び出されるのを待機
  try {
    // 両方のロックが必要な処理を実行
  } finally {
    lockX.unlock();
  }
} finally {
  lockY.unlock();
}
```

どちらのエージェントも、自分のロックを解放するコードに到達できません。

ロックを待つのはデッドロックに陥る一つの原因にすぎません。2 つのエージェントが互いのメッセージを待つ場合などにも起こります。

デッドロックを防ぐには、各エージェントが厳密に規律を守る必要があります。たとえば、複数のロックが必要な操作では、ロックを取得する順序をプロトコルで指定しなければなりません。各エージェントは、特にエラーが起きたときにも（`try...finally` を使うなどして）ロックが必ず解放されるようにする必要があります。コンパイラーや静的チェッカーのレベルで、このようなプロトコルをどのように強制するかは、現在も活発に研究されています。

### ロックフリーアルゴリズム

ロックは強力で便利ですが（正しく実装されている場合）、やや大がかりでもあります。特に競合がない場合はそうです。上記のミューテックスでは、1 回の読み書きだけで済むような短いクリティカルセクションでも、`Atomics.compareExchange()` と `Atomics.store()`、さらにスピンロック以外では `Atomics.notify()` のオーバーヘッドが発生します。

実際、`Atomics.load(uint16, 0)` のような単純な操作でさえ、内部ロックが必要な場合があります。考えてみると、`Uint16Array` の要素は 2 バイトで構成されています。非常に単純な CPU でメモリーをバイト単位でしか読み取れない場合、リトルエンディアンのバイト順を前提とすると、次のようになります。

```js
const firstByte = uint8[0]; // Uint8Array として見た同じメモリー領域
const secondByte = uint8[1];

const value = firstByte + (secondByte << 8);
```

最初と 2 つ目の文の間に別のエージェントが新しい 2 バイト値を書き込むと、最後の読み取りで一貫した `uint16` 値ではなく、新旧の値のバイトが混ざる場合があります。これは _ティアードリード_ と呼ばれます。同じ要素に対するアトミックな読み書きでは、対象のバイトをロックするか、必要なアトミック性を備えた CPU のネイティブ命令を使うため、読み取りが分断されることはありません。ロックには取得と解放という 2 つの追加手順があり、ロックフリーの実装より大幅に遅くなることがあります。どちらの方法が使われるかは、オペレーティングシステム、CPU アーキテクチャー、JavaScript エンジンなどに加え、操作のバイトサイズにもよります。現在の環境で特定のバイトサイズのアトミック操作がロックなしで実装されているかどうかは、{{jsxref("Atomics.isLockFree()")}} で確認できます。

```js
Atomics.isLockFree(4); // true: 4 バイトのアトミック操作に必要
Atomics.isLockFree(7); // false: 未対応のアトミック要素サイズ
```

すべての操作が _ティアフリー_ というわけではありません。`Int16`、`Uint16`、`Int32`、`Uint32` 型の読み書きは、`Atomics` とインデックスアクセスのどちらを使っても分断されません。ほかのデータ型では、インデックスアクセスを使うと読み書きが分断されることがあります。これを避けるには `Atomics` を使うか、浮動小数点数など未対応の型では独自にロックを実装する必要があります。`Atomics.isLockFree` は、この分断されないという保証がロックによるものか、ネイティブ命令によるものかを示します。

独自のコードでロックを避けることもできます。先ほどのアトミックな乗算のコードを思い出してください。

```js
function atomicMultiply(array, index, multiplier) {
  let oldValue = Atomics.load(array, index);

  while (true) {
    const observed = Atomics.compareExchange(
      array,
      index,
      oldValue,
      oldValue * multiplier,
    );

    if (observed === oldValue) {
      return oldValue;
    }

    oldValue = observed;
  }
}
```

ここでは明示的なロックを使っていません。エージェントが積極的にクリティカルセクションを強制するのではなく、読み書きの一連の処理の間に競合相手がいなくなるまで繰り返し試行します。これにより、競合相手がいない場合の処理をできるだけ速くできますが、競合が激しいと何度も再試行することがあります。

### プロデューサーとコンシューマー間の受け渡し

2 つのスレッドが同じメモリーにアクセスする一般的なケースとして、一方が _プロデューサー_、もう一方が _コンシューマー_ である場合があります。通常のロックでは、毎回両方のエージェントがロックを競います。データがまだ準備できていない場合（たとえば、プロデューサーがコンシューマーによる読み取りを確認したり、コンシューマーがプロデューサーによる書き込みを確認したりする場合。これを追跡するには別の準備完了フラグも必要です）、そのエージェントは再びスリープし、もう一方のエージェントにロックを譲ります。これは効率的ではありません。_受け渡し_ パターンでは、ロックと準備完了フラグを 1 つのプロトコルにまとめ、2 つのエージェントが交互に処理します。

ここでも、2 要素の共有メモリーから始めます。最初の要素は状態フラグで、`0` は空、`1` は満杯を表します。2 つ目の要素には値を 1 つ格納します。

```js
const sab = new SharedArrayBuffer(8);
const shared = new Int32Array(sab);
```

プロデューサーは、値のスロットが「満杯」（つまり、コンシューマーがまだ読み取っていない）である間、待機します。スロットが「空」になると、新しい値を書き込んでコンシューマーに通知します。

```js
// -- producer.js --
function produce(value) {
  while (Atomics.load(shared, 0) !== 0) {
    Atomics.wait(shared, 0, 1);
  }

  shared[1] = value;
  Atomics.store(shared, 0, 1);
  Atomics.notify(shared, 0, 1);
}

produce(63);
produce(64);
```

反対に、コンシューマーは値のスロットが「空」である間待機し、「満杯」になると新しい値を読み取ります。

```js
// -- consumer.js --
function consume() {
  while (Atomics.load(shared, 0) !== 1) {
    Atomics.wait(shared, 0, 0);
  }

  const value = shared[1];
  Atomics.store(shared, 0, 0);
  Atomics.notify(shared, 0, 1);
  return value;
}

console.log(consume()); // 63
console.log(consume()); // 64
```

このプロトコルは、プロデューサーとコンシューマーがそれぞれ 1 つだけであることを前提とします。プロデューサーが複数いる場合、2 つのエージェントがどちらもスロットを空と判断し、互いのデータを上書きする可能性があります。そのため、プロデューサー間には依然としてミューテックスが必要です。コンシューマーの場合も同様です。それでも、すべてのプロデューサーとコンシューマーが共有するロックよりは改善されています。プロデューサーとコンシューマーの _グループ_ 間で、競合せずに処理を交互に行えるからです。

## 共有メモリーを使った数当てゲーム

このガイドの締めくくりとして、[数当てゲーム](#communication_via_messages)をこの受け渡しパターンで再実装してみましょう。両方のエージェントは、生成と消費を交互に行います。ワーカーが予想を生成し、メインスレッドがそれを消費してフィードバックを生成します。2 つの整数を共有します。

- `shared[0]` はどちらの順番かを示します。ワーカーは `0`、メインスレッドは `1` です。
- `shared[1]` は、順番に応じて予想またはフィードバックを保持します。フィードバックは、「小さすぎる」が `-1`、「大きすぎる」が `1`、「正解」が `0` です。

```js
// -- main.js --
const worker = new Worker("./worker.js", { type: "module" });
const sab = new SharedArrayBuffer(8);
const shared = new Int32Array(sab);
const secretNumber = 63;

// 順番フラグの初期値は 0 のため、worker が最初に実行
worker.postMessage(sab);

// worker の開始まで待機
// メインスレッドがイベントループに戻ってから worker が開始する場合に備え
await new Promise((resolve) => {
  worker.addEventListener("message", resolve, { once: true });
});

while (true) {
  // worker の番が終わるまで待機
  while (Atomics.load(shared, 0) !== 1) {
    // worker の復帰が早い想定でビジーウェイトを使用
    // メインスレッドで Atomics.wait() は使用不可
    // 複雑な状況ではメインスレッドのブロックを避け
    // Atomics.waitAsync() を使用
    Atomics.pause();
  }

  const workerGuess = shared[1];
  console.log("ワーカーの予想:", workerGuess);
  const feedback =
    workerGuess < secretNumber ? -1 : workerGuess > secretNumber ? 1 : 0;

  shared[1] = feedback;
  Atomics.store(shared, 0, 0);
  Atomics.notify(shared, 0, 1);

  if (feedback === 0) {
    console.log("ワーカーが秘密の数を正しく予想しました！");
    break;
  }
}
```

```js
// -- worker.js --
const sab = await new Promise((resolve) => {
  self.addEventListener("message", (e) => resolve(e.data), { once: true });
});
const shared = new Int32Array(sab);
let low = 0;
let high = 100;

// worker の開始をメインスレッドに通知
self.postMessage("準備完了");

while (true) {
  const lastGuess = Math.floor((low + high) / 2);
  // worker が予想して受け渡しを開始
  shared[1] = lastGuess;
  Atomics.store(shared, 0, 1);
  Atomics.notify(shared, 0, 1);

  // メインエージェントがフィードバックを書き込むまで待機
  while (Atomics.load(shared, 0) !== 0) {
    Atomics.wait(shared, 0, 1);
  }

  const feedback = shared[1];
  if (feedback === 0) {
    console.log("やった！");
    break;
  }
  if (feedback === -1) {
    low = lastGuess + 1;
  } else if (feedback === 1) {
    high = lastGuess - 1;
  }
  if (low > high) {
    throw new Error(
      "main.js からのフィードバックに矛盾があり、main が不正をしている疑いがあります",
    );
  }
}
```

これは同じ機能を実装しています。どちらのループも同期的であることに注目してください。メッセージをやり取りするより、ずっと効率的なはずです。

## 関連情報

- [JavaScript の実行モデル](/ja/docs/Web/JavaScript/Reference/Execution_model)
- [ウェブワーカー API](/ja/docs/Web/API/Web_Workers_API)
- {{jsxref("SharedArrayBuffer")}}
- {{jsxref("Atomics")}}
- {{domxref("Worker.postMessage()")}}

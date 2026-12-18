---
title: DisposableStack.prototype.move()
short-title: move()
slug: Web/JavaScript/Reference/Global_Objects/DisposableStack/move
l10n:
  sourceCommit: 11449f5f9b7c64af49c2a1c54e3332e473ace92b
---

**`move()`** は {{jsxref("DisposableStack")}} インスタンスのメソッドで、このスタックと同じディスポーザーを含む新しい `DisposableStack` インスタンスを作成し、ディスポーザーを呼び出すことなくこのスタックを破棄済みとしてマークします。

## 構文

```js-nolint
move()
```

### 引数

なし。

### 返値

新しい {{jsxref("DisposableStack")}} インスタンスです。

### 例外

- {{jsxref("ReferenceError")}}
  - : スタックがすでに破棄されている場合に発生します。

## 解説

`move()` の主な目的は、破棄の責任を現在のスコープの外へ移すことです。例えば、関数がリソースの所有権を取得し、エラーが発生した場合はそれらを破棄できます。すべてが正常に完了した場合は、これらのリソースを返して所有権を呼び出し元へ移します。

所有権の移転に `move()` を使用する場合、`move()` の呼び出しは制御フローの最後のステップにしてください。コードが `move()` で所有権を放棄した時点から、呼び出し元が返値から所有権を取得するまでの間に所有者が存在しないためです。

```js example-good
let resource1;

function init() {
  using disposer = new DisposableStack();
  resource1 = disposer.use(getResource1());
  // ...
  // 返す直前に所有権を放棄
  return disposer.move();
}

// 返された直後に所有権を取得
using disposer = init();
```

```js example-bad
let resource1;

function init() {
  using disposer = new DisposableStack();
  resource1 = disposer.use(getResource1());
  // ...
  const newDisposer = disposer.move();
  // この行の間にコードが追加されてエラーが発生すると、
  // resource1 を解放する所有者が存在しない
  return newDisposer;
}

using disposer = init();
```

次のパターンには注意してください。多くの場合、「良い」パターンを使用すると使いにくくなる可能性があります。

```js
function init() {
  using disposer = new DisposableStack();
  const resource1 = disposer.use(getResource1());
  // ...
  return { disposer: disposer.move(), resource1 };
}

const { resource1, ...rest } = init();
// この行の間にコードが追加されてエラーが発生すると、
// resource1 を解放する所有者が存在しない
using disposer = rest.disposer;
```

リソースを破棄したくない場合があるときにも、`move()` を条件付きの破棄に使用できます。例えば、次のようになります。

```js
using disposer = new DisposableStack();
const server = disposer.use(makeServer());
await server.init();
if (server.ready) {
  // サーバーの初期化に成功したため、プログラムの残りの期間も稼働させる。
  // ディスポーザーを放棄し、取得し直さないので、もう破棄されない。
  disposer.move();
}
// disposer.move() を実行せずにスコープの末尾に到達した場合、
// サーバーは何らかの理由で準備できていないため、
// ディスポーザーを破棄することでリソースを破棄する。
```

## 例

### スタックの所有権を取得する

```js
function consumeStack(stack) {
  using newStack = stack.move(); // newStack がディスポーザーの所有権を持つ
  console.log(stack.disposed); // true
  console.log(newStack.disposed); // false
  // 関数が終了する直前に newStack が破棄される
}

const stack = new DisposableStack();
console.log(stack.disposed); // false
consumeStack(stack);
console.log(stack.disposed); // true
```

### 2 つのコードパスでリソースを破棄できるようにする

`move()` の主な用途は、1 つ以上のリソースがあり、それらをすぐに破棄するか、後で使用するために保持するかを選択できる場合です。この場合、リソースを `DisposableStack` に格納し、後で使用するために保持する必要がある場合に `move()` を呼び出します。

```js
class PluginHost {
  #disposed = false;
  #disposables;
  #channel;
  #socket;

  constructor() {
    // コンストラクターの終了時に破棄される DisposableStack を作成する。
    // 構築に成功した場合は、`disposer` 内のすべてを `#disposables` に移動し、
    // 後で破棄されるようにする。
    using disposer = new DisposableStack();

    // process.send/process.on("message") を囲む IPC アダプターを作成する。
    // 破棄時に process.on("message") の購読を解除する。
    this.#channel = disposer.use(new NodeProcessIpcChannelAdapter(process));

    // Node.js IPC チャンネルでメッセージを送受信する
    // 疑似ウェブソケットを作成する。
    this.#socket = disposer.use(new NodePluginHostIpcSocket(this.#channel));

    // ここまで到達した場合、構築中にエラーは発生していない。
    // ディスポーザーを安全に `disposer` から `#disposables` に移動できる。
    this.#disposables = disposer.move();

    // 構築に失敗した場合、上記の行に到達する前に `disposer` が破棄される。
    // イベントハンドラーが削除され、`#channel` と `#socket` が GC 対象になる。
  }

  [Symbol.dispose]() {
    if (this.#disposed) {
      return;
    }
    this.#disposed = true;
    // `this.#disposables` を `using` 変数に入れ、
    // 関数の終了時に自動的に破棄されるようにする。
    using disposables = this.#disposables;

    // 注: 下記の `disposables[Symbol.dispose]()` の呼び出しで
    // `#socket` と `#channel` が破棄されるため、ここで解放できる。
    // すべてのディスポーザブルで必須ではないが、これらのオブジェクトは
    // もう使用できないため、後始末として適切である。
    this.#socket = undefined;
    this.#channel = undefined;
    this.#disposables = undefined;
  }
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`DisposableStack.prototype.move` のポリフィル (`core-js`)](https://core-js.io/docs/features/ecmascript/explicit-resource-management)
- [JavaScript のリソース管理](/ja/docs/Web/JavaScript/Guide/Resource_management)
- {{jsxref("DisposableStack")}}
- {{jsxref("DisposableStack.prototype.dispose()")}}

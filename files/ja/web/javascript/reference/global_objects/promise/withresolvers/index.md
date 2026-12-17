---
title: Promise.withResolvers()
short-title: withResolvers()
slug: Web/JavaScript/Reference/Global_Objects/Promise/withResolvers
l10n:
  sourceCommit: 9de14917b151f7db567a65d44c2685cea754b12a
---

**`Promise.withResolvers()`** 静的メソッドは、新しい {{jsxref("Promise")}} オブジェクトと、{{jsxref("Promise/Promise", "Promise()")}} コンストラクターの `executor` に渡される 2 つの引数に対応する、解決または拒否の 2 つの関数を含むオブジェクトを返します。

## 構文

```js-nolint
Promise.withResolvers()
```

### 引数

なし。

### 返値

以下のプロパティを格納するプレーンオブジェクトです。

- `promise`
  - : {{jsxref("Promise")}} オブジェクトです。
- `resolve`
  - : プロミスを解決する関数です。意味については {{jsxref("Promise/Promise", "Promise()")}} コンストラクターのリファレンスを参照してください。
- `reject`
  - : プロミスを拒否する関数です。意味については {{jsxref("Promise/Promise", "Promise()")}} コンストラクターのリファレンスを参照してください。

## 解説

`Promise.withResolvers()` は以下のコードと全く同じです。

```js
let resolve, reject;
const promise = new Promise((res, rej) => {
  resolve = res;
  reject = rej;
});
```

ただし、こちらはより簡潔であり、{{jsxref("Statements/let", "let")}} を使用する必要はありません。

`Promise.withResolvers()` を使用する場合の主な違いは、解決関数や拒否関数が、`executor` 内で一度だけ作成して使用されるのではなく、プロミス自身と同じスコープに存在するという点です。これにより、特にストリームやキューのような繰り返し発生するイベントで再利用する場合など、より高度な用途が可能になります。また、一般に、`executor` 内に多くのロジックをラップするよりも入れ子の数が少なくなります。

`Promise.withResolvers()` は汎用的であり、サブクラス化に対応しています。つまり、`Promise` のサブクラスで呼び出すことができ、その結果にはサブクラスの型のプロミスが格納されます。これを行うには、サブクラスのコンストラクターが [`Promise()`](/ja/docs/Web/JavaScript/Reference/Global_Objects/Promise/Promise) コンストラクターと同じ呼び出し形式を実装する必要があります。つまり、`resolve` と `reject` コールバックを引数として呼び出せる単一の `executor` 関数を受け入れる必要があります。

## 例

### ストリームを非同期反復可能オブジェクトに変換

`Promise.withResolvers()` の使用例は、プロミスの `executor` 内にラップできないイベントリスナーによって解決または拒否されるプロミスが必要な場合です。次の例は、Node.js の[読み取り可能なストリーム](https://nodejs.org/api/stream.html#class-streamreadable)を[非同期反復可能オブジェクト](/ja/docs/Web/JavaScript/Reference/Statements/async_function*)に変換します。ここでの各プロミスは利用可能なデータの単一のバッチを表し、現在のバッチが読み込まれるたびに、次のバッチのために新しいプロミスが作成されます。イベントリスナーは一度しか付加されませんが、実際には毎回、異なるバージョンの `resolve` 関数と `reject` 関数を呼び出していることに注意してください。

```js
async function* readableToAsyncIterable(stream) {
  let { promise, resolve, reject } = Promise.withResolvers();
  stream.on("error", (error) => reject(error));
  stream.on("end", () => resolve());
  stream.on("readable", () => resolve());

  while (stream.readable) {
    await promise;
    let chunk;
    while ((chunk = stream.read())) {
      yield chunk;
    }
    ({ promise, resolve, reject } = Promise.withResolvers());
  }
}
```

### Promise 以外のコンストラクターに対する withResolvers() の呼び出し

`Promise.withResolvers()` は汎用メソッドです。これは、`Promise()` コンストラクターと同じ呼び出し形式を実装した任意のコンストラクターで呼び出すことができます。例えば、`console.log` を `resolve` と `reject` 関数として `executor` に渡すコンストラクターに対して呼び出すことができます。

```js
class NotPromise {
  constructor(executor) {
    // "resolve" 関数と "reject" 関数はネイティブのプロミスと同じような
    // 振る舞いはしませんが、Promise.withResolvers() はそれらをそのまま返します。
    executor(
      (value) => console.log("Resolved", value),
      (reason) => console.log("Rejected", reason),
    );
  }

  static withResolvers = Promise.withResolvers;
}

const { promise, resolve, reject } = NotPromise.withResolvers();
resolve("hello");
// Logs: Resolved hello
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`Promise.withResolvers` のポリフィル (`core-js`)](https://core-js.io/docs/features/ecmascript/promise)
- [es-shims による `Promise.withResolvers` のポリフィル](https://www.npmjs.com/package/promise.withresolvers)
- [プロミスの使用](/ja/docs/Web/JavaScript/Guide/Using_promises)ガイド
- {{jsxref("Promise")}}
- [`Promise()` コンストラクター](/ja/docs/Web/JavaScript/Reference/Global_Objects/Promise/Promise)

---
title: Promise() コンストラクター
short-title: Promise()
slug: Web/JavaScript/Reference/Global_Objects/Promise/Promise
l10n:
  sourceCommit: 9de14917b151f7db567a65d44c2685cea754b12a
---

**`Promise()`** コンストラクターは {{jsxref("Promise")}} オブジェクトを生成します。主に、まだプロミスに対応していないコールバックベースの API をラップするために使用されます。

{{InteractiveExample("JavaScript デモ: Promise() コンストラクター", "taller")}}

```js interactive-example
const promise1 = new Promise((resolve, reject) => {
  setTimeout(() => {
    resolve("foo");
  }, 300);
});

promise1.then((value) => {
  console.log(value);
  // 予想される結果: "foo"
});

console.log(promise1);
// 予想される結果: [object Promise]
```

## 構文

```js-nolint
new Promise(executor)
```

> [!NOTE]
> `Promise()` は [`new`](/ja/docs/Web/JavaScript/Reference/Operators/new) 付きでないと構築できません。`new` なしで呼び出そうとすると {{jsxref("TypeError")}} が発生します。

### 引数

- `executor`
  - : コンストラクターが実行する関数 ({{jsxref("Function")}}) です。これは、引数として `resolveFunc` と `rejectFunc` の 2 つの関数を受け取ります。`executor` 内で発生したエラーはすべてプロミスを拒否させ、返値は無視されます。`executor` の意味は下記で詳しく説明します。

### 返値

`new` で呼び出されると、`Promise` コンストラクターはプロミスオブジェクトを返します。このプロミスオブジェクトは、関数 `resolveFunc` または `rejectFunc` のどちらかが呼び出されると、「解決済み」になります。`resolveFunc` を呼び出して別のプロミスオブジェクトを引数として渡すと、最初のプロミスは「解決済み」となりますが、まだ「決定済み」ではないことに注意してください。詳しくは[プロミスの解説](/ja/docs/Web/JavaScript/Reference/Global_Objects/Promise#解説)を参照してください。

## 解説

従来は、プロミスが登場する前から、非同期タスクはコールバックとして設計されていました。

```js
readFile("./data.txt", (error, result) => {
  // このコールバックは、タスクが完了したときに
  // 最終的な `error` または `result` を伴って呼び出されます。結果に依存する操作は、
  // このコールバック内で定義する必要があります。
});
// この位置のコードは、`readFile` リクエストが発行された直後に実行されます。
// コールバックが呼ばれるのを待たないため、
// `readFile` は「非同期」と見なされます。
```

プロミスがもたらすコードの読みやすさの向上や言語機能を活用するため、`Promise()` コンストラクターを使用してコールバックベースの API をプロミスベースの API に変換できます。

> [!NOTE]
> タスクがすでにプロミスベースである場合、`Promise()` コンストラクターはおそらく必要ありません。

`executor` は、コールバックの結果をプロミスに結びつけるカスタムコードです。プログラマーであるあなたが `executor` を書きます。その呼び出し形式は次のようになります。

```js
function executor(resolveFunc, rejectFunc) {
  // 通常、コールバックを受け入れる非同期操作、
  // 例えば上記の `readFile` 関数のようなもの
}
```

`resolveFunc` と `rejectFunc` も関数で、実際には好きな名前を付けることができます。呼び出し形式は単純で、任意の型の引数を 1 つだけ受け取ります。

```js
resolveFunc(value); // 解決時に呼び出し
rejectFunc(reason); // 拒否時に呼び出し
```

`resolveFunc` に渡す `value` 引数は、別のプロミスオブジェクトにすることができます。その場合、新しく構築されたプロミスの状態は、渡されたプロミスに「ロックイン」（[解決関数](#resolve-関数)の一部）されます。`rejectFunc` は、[`throw`](/ja/docs/Web/JavaScript/Reference/Statements/throw) 文に近い意味を持つため、`reason` は通常 [`Error`](/ja/docs/Web/JavaScript/Reference/Global_Objects/Error) インスタンスです。`value` または `reason` のいずれかを省略すると、プロミスは `undefined` で履行または拒否されます。

`executor` の完了状態は、プロミスの状態に制限された効果しか持ちません。

- `executor` の返値は無視されます。`executor` 内の `return` 文は制御フローにのみ影響し、関数のどの部分が実行されるかを変更しますが、プロミスの履行値には影響しません。`executor` が終了し、今後 `resolveFunc` または `rejectFunc` が呼び出されることが不可能な場合（例えば、非同期タスクがスケジュールされていない場合）、プロミスは永久に待機状態のままとなります。
- `executor` 内でエラーが発生した場合、`resolveFunc` または `rejectFunc` がまだ呼び出されていない限り、プロミスは拒否されます。

> [!NOTE]
> 待機中のプロミスが存在しても、プログラムの終了を妨げることはありません。イベントループが空の場合、待機中のプロミスがあってもプログラムは終了します（待機中のプロミスは必ず永久に待機状態となるためです）。

以下に、典型的な流れの概要を示します。

1. コンストラクターが新しい `Promise` オブジェクトを生成する時点において、`resolveFunc` と `rejectFunc` に対応する関数ペアも生成されます。これらは `Promise` オブジェクトに「結び付け」られます。
2. `executor` は通常、コールバックベースの API を提供する特定の非同期操作をラップします。コールバック（元のコールバックベースの API に渡すもの）は `executor` コード内で定義されるため、`resolveFunc` と `rejectFunc` にアクセスできます。
3. `executor` は、`resolveFunc` および `rejectFunc` 関数を引数として、同期的に（`Promise` が構築されるとすぐに）呼び出されます。
4. `executor` 内のコードには、何らかの操作を実行する機会があります。非同期タスクが最終的に完了すると、`resolveFunc` または `rejectFunc` による副作用を通じて、そのことがプロミスインスタンスに通知されます。この副作用により、`Promise` オブジェクトが「解決済み」になります。
   - `resolveFunc` が最初に呼び出されると、渡された値が[解決](#resolve-関数)されます。プロミスは、待機状態のままになる場合（別の [thenable](/ja/docs/Web/JavaScript/Reference/Global_Objects/Promise#thenables) が渡された場合）、履行される場合（thenable ではない値が渡されたほとんどの場合）、または拒否される場合（不正な解決値の場合）があります。
   - `rejectFunc` が最初に呼び出されると、プロミスは直ちに拒否されます。
   - 解決関数（`resolveFunc` または `rejectFunc`）のいずれかが呼び出されると、プロミスは解決された状態になります。`resolveFunc` または `rejectFunc` の最初の呼び出しのみがプロミスの最終的な状態に影響し、その後のいずれかの関数への呼び出しは、履行値や拒否理由を変更することも、最終的な状態を「履行済み」から「拒否済み」、またはその逆に切り替えることもできません。
   - `executor` がエラーを発生させて終了した場合、プロミスは拒否されます。ただし、解決関数のいずれかがすでに呼び出されている場合（プロミスがすでに解決されている場合）、そのエラーは無視されます。
   - プロミスを解決しても、必ずしもプロミスが履行されたり拒否されたり（決定）するわけではありません。別の thenable で解決されたためにプロミスがまだ待機状態である場合がありますが、最終的な状態は解決された thenable の状態と一致します。
5. プロミスが決定すると、{{jsxref("Promise/then", "then()")}}、{{jsxref("Promise/catch", "catch()")}}、{{jsxref("Promise/finally", "finally()")}} を通じて関連付けられたハンドラーが非同期で呼び出されます。最終的な履行値または拒否理由は、履行ハンドラーおよび拒否ハンドラーの呼び出しに入力引数として渡されます（[プロミスの連鎖](/ja/docs/Web/JavaScript/Reference/Global_Objects/Promise#プロミスの連鎖)を参照）。

例えば、上記のコールバックベースの `readFile` API は、プロミスベースの API に変換することができます。

```js
const readFilePromise = (path) =>
  new Promise((resolve, reject) => {
    readFile(path, (error, result) => {
      if (error) {
        reject(error);
      } else {
        resolve(result);
      }
    });
  });

readFilePromise("./data.txt")
  .then((result) => console.log(result))
  .catch((error) => console.error("Failed to read data"));
```

`resolve` コールバックと `reject` コールバックは、executor 関数のスコープ内でのみ利用できるため、プロミスが構築された後にそれらにアクセスすることはできません。プロミスを解決方法を決定する前に構築したい場合は、代わりに {{jsxref("Promise.withResolvers()")}} メソッドを使用できます。このメソッドは、`resolve` と `reject` の関数を公開します。

### resolve 関数

`resolve` 関数は、以下の動作をします。

- 新しく作成したプロミス自身で呼び出された場合（「連結された」プロミス）、プロミスは {{jsxref("TypeError")}} で拒否されます。
- [thenable](/ja/docs/Web/JavaScript/Reference/Global_Objects/Promise#thenables) でない値（プリミティブ、またはプロパティが存在しない場合も含め、`then` プロパティが呼び出せないオブジェクト）で呼び出された場合、プロミスは直ちにその値で履行されます。
- thenable 値（別の `Promise` インスタンスを含む）で呼び出された場合、thenable の `then` メソッドが保存され、将来呼び出されます（常に非同期で呼び出されます）。`then` メソッドは、`executor` 関数に渡す `resolveFunc` および `rejectFunc` とまったく同じ動作をする 2 つの新しい関数をコールバックとして受け取ります。`then` メソッドの呼び出しで例外が発生した場合、現在のプロミスは発生したエラーで拒否されます。

最後の場合、これは次のようなコードを意味しています。

```js
new Promise((resolve, reject) => {
  resolve(thenable);
});
```

概ね次のコードと同等です。

```js
new Promise((resolve, reject) => {
  try {
    thenable.then(
      (value) => resolve(value),
      (reason) => reject(reason),
    );
  } catch (e) {
    reject(e);
  }
});
```

ただし、`resolve(thenable)` の場合は次の点で異なります。

1. `resolve` は同期的に呼び出されるため、`anotherPromise.then()` を通してハンドラーを添付しても、そのハンドラーがまだ呼び出されていなくても、`resolve` または `reject` を再度呼び出しても効果はありません。
2. `then` メソッドは非同期で呼び出されるため、thenable が渡されてもプロミスが直ちに解決されることはありません。

`resolve` は、`thenable.then()` が `value` として渡した値を再び `resolve` に渡すため、リゾルバー関数は入れ子になった thenable を平坦化できます。つまり、ある thenable が別の thenable を指定して `onFulfilled` ハンドラーを呼び出す場合です。この効果により、実際のプロミスの履行ハンドラーが thenable を履行値として受け取ることは決してありません。

## 例

### コールバックベースの API をプロミスベースのものに変換

プロミス機能を関数に提供するには、適切なタイミングで `resolve` および `reject` 関数を呼び出してプロミスを返します。

```js
function myAsyncFunction(url) {
  return new Promise((resolve, reject) => {
    const xhr = new XMLHttpRequest();
    xhr.open("GET", url);
    xhr.onload = () => resolve(xhr.responseText);
    xhr.onerror = () => reject(xhr.statusText);
    xhr.send();
  });
}
```

### resolveFunc の呼び出しの効果

`resolveFunc` を呼び出すとプロミスが解決されるため、その後 `resolveFunc` または `rejectFunc` を再度呼び出しても効果はありません。 ただし、プロミスは待機中、履行済みまたは拒否済みの、いずれかの状態を持つことがあります。

この `pendingResolved` プロミスは、作成された時点で解決されます。これはすでに内部プロミスの最終的な状態と一致するように「ロックイン」されているためで、executor 内で後から `resolveOuter` や `rejectOuter` を呼び出したりエラーが発生したりしても、最終的な状態には影響しません。ただし、内部プロミスは 100ミリ秒経過するまで待機状態であるため、外部プロミスも待機状態になります。

```js
const pendingResolved = new Promise((resolveOuter, rejectOuter) => {
  resolveOuter(
    new Promise((resolveInner) => {
      setTimeout(() => {
        resolveInner("inner");
      }, 100);
    }),
  );
});
```

この `fulfilledResolved` プロミスは、解決された瞬間に履行されます。これは、thenable ではない値で解決されるためです。ただし、作成された時点ではまだ `resolve` や `reject` が呼び出されていないため、未解決の状態です。未解決のプロミスは、必ず待機状態になります。

```js
const fulfilledResolved = new Promise((resolve, reject) => {
  setTimeout(() => {
    resolve("outer");
  }, 100);
});
```

`rejectFunc` を呼び出すと、明らかにプロミスが拒否されます。しかし、`resolveFunc` コールバックが呼び出された場合でも、プロミスを即座に拒否させるには、2 つの方法があります。

```js
// 1. プロミスそのもので解決
const rejectedResolved1 = new Promise((resolve) => {
  // メモ: resolve は非同期で呼び出さなければならず、
  // rejectedResolved1 変数を初期化する
  setTimeout(() => resolve(rejectedResolved1)); // TypeError: Chaining cycle detected for promise #<Promise>
});

// 2. `then` プロパティにアクセスすると発生するオブジェクトで解決
const rejectedResolved2 = new Promise((resolve) => {
  resolve({
    get then() {
      throw new Error("then プロパティが取得できません");
    },
  });
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`Promise` のポリフィル (`core-js`)](https://core-js.io/docs/features/ecmascript/promise)
- [プロミスの使用](/ja/docs/Web/JavaScript/Guide/Using_promises)
- {{jsxref("Promise.withResolvers()")}}

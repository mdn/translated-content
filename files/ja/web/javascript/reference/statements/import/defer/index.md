---
title: import defer
slug: Web/JavaScript/Reference/Statements/import/defer
l10n:
  sourceCommit: 696a0436bb4dd20eb4d30ac3f1d4fc5140d1eee9
---

{{SeeCompatTable}}

**`import defer`** 宣言は通常の [`import`](/ja/docs/Web/JavaScript/Reference/Statements/import) 宣言と同様に動作しますが、[遅延評価されるモジュール名前空間オブジェクト](#遅延評価されるモジュール名前空間オブジェクト)を返します。モジュールとその依存関係は事前に[読み込み](/ja/docs/Web/JavaScript/Guide/Modules/Module_graph#グラフの読み込み)および[リンク](/ja/docs/Web/JavaScript/Guide/Modules/Module_graph#モジュールのリンク)されますが、名前空間のプロパティにアクセスするまで、それらの同期的な[評価](/ja/docs/Web/JavaScript/Guide/Modules/Module_graph#モジュールの評価)は遅延されます。[最上位の `await`](#最上位の_await) を使用するモジュールは、先行して評価されます。

## 構文

```js-nolint
import defer * as name from "module-name";
```

- `name`
  - : 遅延評価されるモジュール名前空間オブジェクトを参照する名前です。有効な JavaScript の識別子でなければなりません。
- `module-name`
  - : インポート元のモジュールです。通常の `import` 宣言の [`module-name`](/ja/docs/Web/JavaScript/Reference/Statements/import#構文) と同じように処理されます。

[インポート属性](/ja/docs/Web/JavaScript/Reference/Statements/import/with)も、モジュール指定子の後に `with` 節を使用して対応しています。

`defer` は予約語ではありません。例えば、`import defer from "./module.js"` は、ローカルバインディングの名前が `defer` である通常のデフォルトインポートです。

## 解説

デフォルトでは、`import` 宣言はモジュール指定子の解決、モジュールソースコードの取得、構文解析（推移的な依存関係の検出を含む）、リンク、評価を一度に多くの処理を行います。この即時評価の形式は、起動が遅くなる、評価の環境が十分に準備されていない、モジュールを評価する必要がない場合など、常に望ましいとは限りません。

「インポートフェーズ修飾子」を使用すると、モジュールのインポート処理を特定のフェーズで停止できます。`import` の後に `defer` を追加すると、同期的に評価できる（つまり、最上位の `await` を使用しない）モジュールのソースコードはリンクされますが、評価されないままになります。遅延評価される名前空間を介してエクスポートにアクセスすると、モジュールとその前に評価する必要がある依存関係が同期的に評価されます。アクセスは、評価が完了した後にエクスポートの値を返します。これは、要求されたエクスポートを初期化するために必要なコードだけでなく、モジュールの最上位のコード全体を実行します。独自の `import defer` 宣言でインポートされた推移的な依存関係は、遅延されたままにできます。

一時停止されたサブグラフを同期的に評価できることを保証することで、`import defer` はモジュールを使用する箇所にほとんどコード変更を加えずに組み込むことができます。

```js
// 変更前:
import * as ts from "typescript";
// TypeScript モジュールグラフ全体がここで評価される

function compileFile(path) {
  const program = ts.createProgram([path], {});
}
```

```js
// 変更後:
import defer * as ts from "typescript";
// コードは評価されない。起動が速くなる可能性がある

function compileFile(path) {
  // `ts.createProgram` にアクセスした時点、つまり
  // `compileFile` が呼び出された時点で TypeScript モジュールグラフを評価
  // `compileFile` が呼び出されなければ、モジュールグラフも評価されない
  const program = ts.createProgram([path], {});
}
```

> [!WARNING]
> インポートを遅延すると、副作用が発生するタイミングが変わります。ポリフィルをインストールするモジュールなど、残りのコードが実行される前に副作用が必要なモジュールは遅延させないでください。

[`import source`](/ja/docs/Web/JavaScript/Reference/Statements/import/source) と異なり、遅延モジュールの依存関係は事前に[読み込まれ](/ja/docs/Web/JavaScript/Guide/Modules/Module_graph#グラフの読み込み)、モジュールは事前にリンクされるため、モジュールを使用する前に不足している依存関係や無効なインポートを検出できます。ソースフェーズのインポートでは依存関係を読み込まず、モジュールをどのようにインスタンス化するかを制御できます。

[`import()`](/ja/docs/Web/JavaScript/Reference/Operators/import) と異なり、遅延モジュールも事前に取得、構文解析、リンクされるため、不必要な[非同期カラーリング](https://journal.stuffwithstuff.com/2015/02/01/what-color-is-your-function/) <sup>(英語)</sup>（関数呼び出しの連鎖全体を非同期にすること）を避けることができます。`import defer` は、静的分析の向上など、静的宣言が持つ利点の多くも享受できます。

なお、対応しているのは `"namespace import"` 構文だけです。実行は名前空間オブジェクトのプロパティへのアクセスによって開始されるため、`import defer { property } from "./my-module.js"` などは使用できません。

### キャッシュセマンティクス

修飾子はモジュール自体ではなく、インポートに適用されます。アプリケーションの別の箇所で同じモジュールを `defer` なしでインポートした場合、そのモジュールは通常通り評価されます。どちらの形式も同じモジュール状態を共有し、モジュールのコードは最大で 1 回だけ実行されます。インポートフェーズを変更しても、キャッシュ内に別のモジュールは作成されません。

```js
import defer * as ts from "typescript";
// コードは評価されない
import * as ts2 from "typescript";
// TypeScript モジュールグラフ全体がここで評価される

function compileFile(path) {
  // サブグラフはすでに評価済みなので、
  // `ts.createProgram` にアクセスしてもサブグラフは評価されない
  const program = ts.createProgram([path], {});
}
```

対照的に、[インポート属性](/ja/docs/Web/JavaScript/Reference/Statements/import/with)はモジュールの識別に影響を与えることがあります。例えば、テキストモジュールに対応するホストでは、次の 2 つの宣言は異なるモジュール型を要求します。

```js
import * as mod from "./module.js";
import text from "./module.js" with { type: "text" };
```

2つのインポートは、同じ文字列指定子を使用する別のモジュールとして扱われます（ウェブでは、異なる HTTP ヘッダーで要求されます）。対応している属性と、読み込みおよびモジュール識別への影響はホストによって定義されます。

### 遅延評価されるモジュール名前空間オブジェクト

遅延評価されるモジュール名前空間オブジェクトは、通常の[モジュール名前空間オブジェクト](/ja/docs/Web/JavaScript/Reference/Operators/import#モジュール名前空間オブジェクト)とほぼ同様に動作します。プロトタイプは `null`、オブジェクトは拡張不可かつ封印されており、モジュールのエクスポートに対する読み取り専用の生きたバインディングを公開します。文字列キーは列挙可能で辞書順に並びます。デフォルトエクスポートは `default` という名前のプロパティとして利用できます。

通常の名前空間との違いは 3 つあります。

- エクスポートを検査する操作は評価を開始し、下記のように評価エラーが発生することがあります。
- [`[Symbol.toStringTag]`](/ja/docs/Web/JavaScript/Reference/Global_Objects/Symbol/toStringTag) プロパティは、評価後も `"Module"`ではなく `"Deferred Module"`です。
- 評価後も `then` という名前のエクスポートを公開しません。`namespace.then` を読み取ると常に `undefined` が返ります。これにより、プロミスの解決処理が名前空間を[Thenable](/ja/docs/Web/JavaScript/Reference/Global_Objects/Promise#Thenable)として扱い、評価を開始することを防ぎます。このようなエクスポートにアクセスするには、通常のインポートを使用するか、`then` を別の名前で再エクスポートする中間モジュールを導入してください。

同じモジュールに対する遅延名前空間と通常の名前空間は、評価後も別々のオブジェクトです。同じモジュールの遅延インポートは、静的でも動的でも、同じ遅延名前空間オブジェクトを共有します。

「キーにアクセスしたときにモジュール評価を開始する」という動作を実装するため、遅延評価されるモジュール名前空間は基本的に、モジュール評価を開始するために次の操作を横取りする {{jsxref("Proxy")}}です。

- `then`以外の文字列キーに対する [`defineProperty()`](/ja/docs/Web/JavaScript/Reference/Global_Objects/Proxy/Proxy/defineProperty)。例えば、`Object.defineProperty(namespace, "value", {})`。

  > [!NOTE]
  > モジュール名前空間オブジェクトは拡張不可かつ封印されているため、値を含むプロパティ記述子を意味を持つ形で追加したり変更したりできません。それでも、操作が失敗した場合でも評価は開始されます。
  >
  > プロキシーは [`set()`](/ja/docs/Web/JavaScript/Reference/Global_Objects/Proxy/Proxy/set)を横取りしません。`namespace.value = 1;` などのプロパティ設定は常に失敗します。

- `then`以外の文字列キーに対する [`deleteProperty()`](/ja/docs/Web/JavaScript/Reference/Global_Objects/Proxy/Proxy/deleteProperty)。例えば、`delete namespace.value`。

  > [!NOTE]
  > 名前空間が持つプロパティは実際には削除できません。それでも、操作が失敗した場合でも評価は開始されます。

- `then`以外の文字列キーに対する [`get()`](/ja/docs/Web/JavaScript/Reference/Global_Objects/Proxy/Proxy/get)および [`getOwnPropertyDescriptor()`](/ja/docs/Web/JavaScript/Reference/Global_Objects/Proxy/Proxy/getOwnPropertyDescriptor)。例えば、`namespace.value`、`namespace["missing"]`、`const { default: value } = namespace`、`Object.getOwnPropertyDescriptor(namespace, "value")`。

  > [!NOTE]
  > 最上位でエクスポートを分割代入すると、そのモジュールの遅延評価は実質的に無効になります。

- `then`以外の文字列キーに対する [`has()`](/ja/docs/Web/JavaScript/Reference/Global_Objects/Proxy/Proxy/has)。例えば、`"value" in namespace`、`Object.hasOwn(namespace, "missing")`。
- [`ownKeys()`](/ja/docs/Web/JavaScript/Reference/Global_Objects/Proxy/Proxy/ownKeys)。例えば、`Object.keys(namespace)`、`Object.getOwnPropertySymbols(namespace)`、`for (const key in namespace) {}`。シンボルキーだけを列挙する場合でも評価が開始されます。

名前空間を参照する、別の変数に代入する、識別子を比較する、関数に渡すだけでは評価は開始されません。`then` や、`namespace[Symbol.toStringTag]` のようなシンボルキー付きプロパティを読み取る場合も評価は開始されません。{{jsxref("Object.getPrototypeOf()")}} または {{jsxref("Object.isExtensible()")}} を呼び出す場合も評価は開始されません。ただし、{{jsxref("Object.isSealed()")}} と {{jsxref("Object.isFrozen()")}} はキーを列挙するため、評価が開始されます。

### 最上位の await

名前空間のプロパティを読み取る操作は同期的なので、非同期モジュール評価を待つことはできません。[最上位の `await`](/ja/docs/Web/JavaScript/Guide/Modules#最上位の_await) を含むモジュールは、評価に必要な依存関係とともに先行して評価されます。さらに遅延インポートで到達するモジュールも含みます。インポート元のモジュールは、この非同期評価が完了するまで、自身の本体の実行を待ちます。

直接インポートするモジュールに最上位の `await` が含まれる場合、その評価は遅延されません。依存関係の一部だけに最上位の `await` が含まれる場合、それらの依存関係は先行して評価されますが、評価に必要でないグラフの同期的な部分は遅延されたままになります。[非同期依存関係を持つモジュールの遅延評価](#非同期依存関係を持つモジュールの遅延評価)を参照してください。

### エラー

読み込み、構文解析、リンクのエラーは遅延されません。例えば、モジュールが見つからない、依存関係に構文エラーがある、名前付きインポートが解決できない場合、遅延名前空間にアクセスしなくてもインポート元のモジュールは実行できなくなります。先行して評価された非同期依存関係で例外が発生した場合も、インポート元のモジュールは実行できません。

遅延評価中に発生したエラーは、評価を開始した操作によって同期的に発生します。この操作の周囲で [`try...catch`](/ja/docs/Web/JavaScript/Reference/Statements/try...catch) を使用して捕捉できます。エラーはキャッシュされるため、その後評価を開始する操作ではモジュールコードを再試行せず、同じエラーが発生します。他のインポートですでにモジュールの評価が失敗した場合も同様です。

モジュールまたはその依存関係が同期的に評価できる状態になっていない場合、その評価を開始する操作は {{jsxref("TypeError")}} を発生します。これは、[循環インポート](/ja/docs/Web/JavaScript/Guide/Modules/Module_graph#循環インポート)など、アクセス先がまだ評価中のモジュールを必要とする場合に発生することがあります。`import defer` 宣言は、すべての循環依存関係を初期化中に安全にアクセスできるとは限りません。準備状態の失敗自体では、要求されたモジュールの評価が失敗したとはみなされません。依存関係が準備できるようになった後、後続のアクセスは成功することがあります。

## 例

### 初回使用時にモジュールを評価する

次のモジュールは、最上位のコードが実行されたときに検索表を初期化します。

```js
// -- squares.js --
console.log("Initializing squares");
const squares = Array.from({ length: 10000 }, (_, index) => index ** 2);

export function getSquare(index) {
  return squares[index];
}
```

インポート元のモジュールは、必要になるまで検索表を初期化せずに同期関数を公開できます。

```js
// -- main.js --
import defer * as squares from "./squares.js";

console.log("Ready");

export function showSquare(index) {
  console.log(squares.getSquare(index));
}

showSquare(3); // "Initializing squares" をログ出力した後、9 をログ出力
showSquare(4); // 16 をログ出力。初期化は繰り返されない
```

`"Ready"` は `"Initializing squares"` より前にログ出力されます。`showSquare()` が呼び出されず、他のインポートによって `squares.js` が評価されない場合、検索表は初期化されません。

### 非同期依存関係を持つモジュールの遅延評価

この例では、（それ自体は同期的な）`report.js` が、非同期の設定モジュールと同期的な書式化モジュールの両方に依存しています。

```js
// -- config.js --
export const locale = await Promise.resolve("en-US");
console.log("Configuration ready");
```

```js
// -- format.js --
console.log("Formatting module evaluated");

export function format(value, locale) {
  return new Intl.NumberFormat(locale).format(value);
}
```

```js
// -- report.js --
import { locale } from "./config.js";
import { format } from "./format.js";

console.log("Report module evaluated");

export function createReport(value) {
  return format(value, locale);
}
```

```js
// -- main.js --
import defer * as report from "./report.js";

console.log("Main module evaluated");
console.log(report.createReport(1000));
```

出力は次のとおりです。

```plain
Configuration ready
Main module evaluated
Formatting module evaluated
Report module evaluated
1,000
```

`config.js` は最上位の `await` を含むため、`main.js` より前に評価されます。`config.js` を評価するために `format.js` と `report.js` を実行する必要はないため、これらの評価は `report.createReport` にアクセスするまで遅延されます。

### 評価エラーの捕捉

```js
// -- broken.js --
export const value = 1;
throw new Error("Initialization failed");
```

```js
// -- main.js --
import defer * as broken from "./broken.js";

for (let attempt = 0; attempt < 2; attempt++) {
  try {
    console.log(broken.value);
  } catch (error) {
    console.log(error.message); // 両方の試行で "Initialization failed"
  }
}
```

例外が発生する前に `value` が初期化されていても、遅延名前空間を介してアクセスすると、キャッシュされた評価エラーが発生します。

### 遅延名前空間のエクスポート

`export defer` 構文はありません（詳細は [`export`](/ja/docs/Web/JavaScript/Reference/Statements/export#再エクスポート_集約)を参照してください）。遅延名前空間をインポートし、そのバインディングを評価を開始せずにエクスポートできます。

```js
// -- features.js --
import defer * as report from "./report.js";

export { report };
```

```js
// -- main.js --
import { report } from "./features.js";

// report のエクスポートにアクセスすると、その遅延評価が開始される
console.log(report.createReport(1000));
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [JavaScript モジュール](/ja/docs/Web/JavaScript/Guide/Modules)ガイド
- {{jsxref("Statements/import", "import")}}
- {{jsxref("Operators/import/defer", "import.defer()")}}

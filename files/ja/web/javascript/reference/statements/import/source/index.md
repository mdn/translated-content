---
title: import source
slug: Web/JavaScript/Reference/Statements/import/source
l10n:
  sourceCommit: 696a0436bb4dd20eb4d30ac3f1d4fc5140d1eee9
---

{{SeeCompatTable}}

**`import source`** 宣言は通常の [`import`](/ja/docs/Web/JavaScript/Reference/Statements/import) 宣言と似ていますが、モジュールのコンパイル済みソースコードを表すオブジェクトを返します。モジュールは[取得](/ja/docs/Web/JavaScript/Guide/Modules/Module_graph#グラフの読み込み)およびコンパイルされますが、依存関係は[読み込まれ](/ja/docs/Web/JavaScript/Guide/Modules/Module_graph#グラフの読み込み)ず、[リンク](/ja/docs/Web/JavaScript/Guide/Modules/Module_graph#モジュールのリンク)や[評価](/ja/docs/Web/JavaScript/Guide/Modules/Module_graph#モジュールの評価)もされません。後から、[動的インポート](/ja/docs/Web/JavaScript/Reference/Operators/import)や [`WebAssembly.instantiate()`](/ja/docs/WebAssembly/Reference/JavaScript_interface/instantiate_static)などを使用して、明示的に評価できます。

`import source` を使用するには、対象モジュールがソースフェーズインポートに対応する種類でなければなりません。現在、ソースフェーズインポートに対応しているのは WebAssembly モジュールだけで、[`WebAssembly.Module`](/ja/docs/WebAssembly/Reference/JavaScript_interface/Module) オブジェクトを返します。JavaScript モジュールのソースオブジェクトは、[ECMAScript Module Phase Imports](https://github.com/tc39/proposal-esm-phase-imports) <sup>(英語)</sup>の提案によって追加される予定です。

## 構文

```js-nolint
import source x from "module-name";
```

- `x`
  - : モジュールソースオブジェクトを参照する名前です。有効な JavaScript の識別子でなければなりません。
- `module-name`
  - : インポート元のモジュールです。通常の `import` 宣言の [`module-name`](/ja/docs/Web/JavaScript/Reference/Statements/import#構文) と同じように処理されます。

[インポート属性](/ja/docs/Web/JavaScript/Reference/Statements/import/with)も、モジュール指定子の後に `with` 節を使用して対応しています。

`source` は予約語ではありません。例えば、`import source from "./module.js"` は、ローカルバインディングの名前が `source` である通常のデフォルトインポートです。

### 例外

- {{jsxref("SyntaxError")}}
  - : 対象モジュールがソースフェーズインポートに対応していない場合に発生します。

## 解説

デフォルトでは、`import` 宣言はモジュール指定子の解決、モジュールソースコードの取得、構文解析（推移的な依存関係の検出を含む）、リンク、評価を一度に多くの処理を行います。この即時評価の形式は、モジュールソースコードをワーカースレッドなどの別のコンテキストで評価する場合など、常に望ましいとは限りません。

_インポートフェーズ修飾子_を使用すると、モジュールのインポート処理を特定のフェーズで停止できます。`import` の後に `source` を追加すると、ソースコードは構文解析およびコンパイルされますが、リンクも評価もされません。ソースインポートではモジュールの推移的な依存関係を読み込みません。

従来は、パイプラインの一部を実行する唯一の方法は、その全体を手動で実装することでした。例えば WebAssembly では、まず [`fetch()`](/ja/docs/Web/API/Fetch_API) を使用してモジュールのバイナリーバイトを取得し、その後 [`WebAssembly.compile()`](/ja/docs/WebAssembly/Reference/JavaScript_interface/compile_static) を使用してコンパイルするか、レスポンスストリームを [`WebAssembly.compileStreaming()`](/ja/docs/WebAssembly/Reference/JavaScript_interface/compileStreaming_static) を使用してコンパイルし、`WebAssembly.Module` オブジェクトを生成します。

```js
const myModuleSource = await WebAssembly.compileStreaming(
  fetch("./my-module.wasm"),
);
```

このような手動のワークフローには、いくつかの問題があります。

- キャッシュ、HTTP ヘッダー設定、モジュール指定子の解決など、デフォルトのモジュールローダーの動作と一致しない可能性がある低レベル操作が多すぎます。
- 手続き的であるため、モジュールの依存関係や評価順序を推論しにくく、特にバンドラーやほかの解析ツールでは問題になります。
- ユーザーランドで生のソースコードを評価することは、厳格な [CSP](/ja/docs/Web/HTTP/Guides/CSP) 設定と互換性がありません。

ソースフェーズインポートを使用すると、これらの問題を回避できます。

```js
import source myModuleSource from "./my-module.wasm";
```

このインポートで取得されるオブジェクトは、{{jsxref("AbstractModuleSource")}} のサブクラスのインスタンスです。ソースフェーズインポートに対応するモジュール型ごとに、独自のサブクラスを定義します。WebAssembly の場合、サブクラスは [`WebAssembly.Module`](/ja/docs/WebAssembly/Reference/JavaScript_interface/Module)です。このオブジェクトは特定のモジュールに対してキャッシュされるため、同じモジュールに解決される後続のソースインポートも、まったく同じオブジェクトを返します。

[`import defer`](/ja/docs/Web/JavaScript/Reference/Statements/import/defer) と異なり、ソースインポートを使用するとリンクも遅延されます。依存関係を事前に読み込んでリンクすることで、モジュールを使用する前に不足している依存関係や無効なインポートを検出できます。ソースフェーズインポートでは依存関係を読み込まず、モジュールをどのようにインスタンス化するかを制御できます。例えば、ソースインポートされた WebAssembly モジュールを異なるインポートで複数回インスタンス化したり、そのインスタンス化をワーカーに委譲したりできます。

[`import()`](/ja/docs/Web/JavaScript/Reference/Operators/import) と異なり、ソースインポートされたモジュールは評価せずに事前に取得およびコンパイルされます。`import source` は、静的分析の向上など、静的宣言が持つ利点の多くも享受できます。

なお、対応しているのは `"default import"` 構文だけです。`import source { property } from "./my-module.wasm"` などは使用できません。

### WebAssembly ソースのインポート

WebAssembly の場合、モジュールをインスタンス化する際にインポートされた値を指定します。

```js
import source myModuleSource from "./my-module.wasm";

const instance = await WebAssembly.instantiate(myModuleSource, {
  env: { log: console.log },
});
const { exports } = instance;
```

通常の WebAssembly モジュールインポートと異なり、モジュールローダーによってリンクされたキャッシュ済みインスタンスを使用するのではなく、指定したインポートを使って新しいインスタンスを作成します。`exports` オブジェクトは JavaScript モジュール名前空間オブジェクトではありません。例えば、WebAssembly のグローバルは、`instance.exports` を通じて `WebAssembly.Global` オブジェクトとして公開されますが、ESM 統合では JavaScript インポーターに値として公開されます。

> [!NOTE]
> WebAssembly のソースフェーズインポートに対応していることは、通常の WebAssembly モジュールインポートに対応していることを意味しません。ホストは `import source mod from "./mod.wasm"` に対応していても、`import * as ns from "./mod.wasm"` を拒否する場合があります。

ソースインポートは、コンパイル設定を含むホストのモジュールローダーを使用します。既定のオプションで `WebAssembly.compileStreaming()` を呼び出す場合と必ずしも等価ではありません。例えば、[Node.js は Wasm インポートに対して JavaScript 文字列組み込み機能を有効にし](https://nodejs.org/api/esm.html#javascript-string-builtins) <sup>(英語)</sup>、予約済みのインポート名とエクスポート名を拒否します。カスタムコンパイルオプションが必要な場合は、直接 WebAssembly コンパイル API を使用してください。

### JavaScript ソースのインポート

JavaScript の場合（提案中の `import(moduleSource)` 対応と、[ECMAScript Module Phase Imports](https://github.com/tc39/proposal-esm-phase-imports) の提案を想定）：

```js
import * as namespace from "./my-module.js";

// 次と等価：

import source myModuleSource from "./my-module.js";

const namespace = await import(myModuleSource);
```

### キャッシュセマンティクス

修飾子はモジュール自体ではなく、インポートに適用されます。アプリケーションの別の箇所で同じモジュールを `source` なしでインポートした場合、そのモジュールは通常通り評価されます。どちらの形式も同じモジュール状態を共有し、モジュールのコードは最大で 1 回だけ実行されます。インポートフェーズを変更しても、キャッシュ内に別のモジュールは作成されません。

```js
import * as x from "foo";
import source xSource from "foo";

console.log((await import(xSource)) === x); // true
```

> [!NOTE]
> このキャッシュ済みインスタンスは `import()` を使用する場合に再利用されますが、WebAssembly を手動でインスタンス化する場合には再利用されません。`WebAssembly.instantiate(modSource, imports)` または `new WebAssembly.Instance(modSource, imports)` を呼び出すごとに、新しいインスタンスが作成され、開始関数を含む初期化が実行されます。対照的に、`WebAssembly.compileStreaming()` はコンパイルだけを行い、モジュールを実行したり ESM モジュールキャッシュを使用したりしません。

対照的に、[インポート属性](/ja/docs/Web/JavaScript/Reference/Statements/import/with)はモジュールの識別に影響を与えることがあります。例えば、テキストモジュールに対応するホストでは、次の 2つの宣言は異なるモジュール型を要求します。

```js
import * as mod from "./module.js";
import text from "./module.js" with { type: "text" };
```

2つのインポートは、同じ文字列指定子を使用する別のモジュールとして扱われます（ウェブでは、異なる HTTPヘッダーで要求されます）。対応している属性と、読み込みおよびモジュール識別への影響はホストによって定義されます。

## 例

### 異なるインポートでモジュールをインスタンス化する

`counter.wasm` が `env`から変更不可の `i32` グローバル変数 `initial` をインポートし、それを使用して内部カウンターを初期化し、`increment` という関数をエクスポートするとします。そのコンパイル済みソースを異なるインポートと独立した内部カウンターで再利用できます。

```js
import source counterSource from "./counter.wasm";

const first = await WebAssembly.instantiate(counterSource, {
  env: { initial: 0 },
});
const second = await WebAssembly.instantiate(counterSource, {
  env: { initial: 100 },
});

console.log(first.exports.increment()); // 1
console.log(first.exports.increment()); // 2
console.log(second.exports.increment()); // 101
```

各インスタンスは独自の内部状態を持ちますが、明示的にインポートされたメモリー、テーブル、またはほかの可変オブジェクトはインスタンス間で共有できます。コンパイル済みソースを[ワーカーに送信](/ja/docs/WebAssembly/Reference/JavaScript_interface/Module#コンパイル済みのモジュールをワーカーに送信)して、そこでインスタンス化することもできます。

### モジュールソースのエクスポート

`export source` 構文はありません（詳細は [`export`](/ja/docs/Web/JavaScript/Reference/Statements/export#再エクスポート_集約)を参照してください）。モジュールソースをインポートし、そのバインディングをモジュールをインスタンス化または評価せずにエクスポートできます。

```js
// -- sources.js --
import source counterSource from "./counter.wasm";

export { counterSource };
```

```js
// -- main.js --
import { counterSource } from "./sources.js";

const instance = new WebAssembly.Instance(counterSource, {
  env: { initial: 0 },
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [JavaScript モジュール](/ja/docs/Web/JavaScript/Guide/Modules)ガイド
- {{jsxref("Statements/import", "import")}}
- {{jsxref("Operators/import/source", "import.source()")}}
- {{jsxref("AbstractModuleSource")}}

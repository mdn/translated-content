---
title: WebAssembly のインポートされたグローバル文字列定数
slug: WebAssembly/Guides/Imported_string_constants
l10n:
  sourceCommit: c0fc8c988385a0ce8ff63887f9a3263caf55a1f9
---

WebAssembly のインポートされたグローバル文字列定数は、従来の文字列インポートに伴う定型的なコードの多くを不要にすることで、Wasm モジュール内で JavaScript 文字列を扱いやすくします。

この記事では、インポートされたグローバル文字列定数の仕組みを説明します。

## 従来の文字列インポートの問題点

まず、WebAssembly において従来どのように文字列がインポートされてきたかを見てみましょう。Wasm モジュールでは、`"string_constants"` と呼ばれる名前空間から次のスニペットでいくつかの文字列をインポートできました。

```wat
(global (import "string_constants" "string_constant_1") externref)
(global (import "string_constants" "string_constant_2") externref)
```

JavaScript 側では、インポートする文字列を `importObject` に指定します。

```js
importObject = {
  // …
  string_constants: {
    string_constant_1: "hello ",
    string_constant_2: "world!",
    // …
  },
};
```

モジュールの関数を使用するために、モジュールをコンパイル／インスタンス化する前に次のようにします。

```js
WebAssembly.instantiateStreaming(fetch("my-module.wasm"), importObject).then(
  (obj) => obj.instance.exports.exported_func(),
);
```

この方法は、いくつかの理由で最適とは言えません。

1. インポートする文字列が増えるごとにダウンロードサイズが大きくなります。この増加分は文字列そのものだけでなく、文字列ごとに Wasm モジュール内のインポートされたグローバル変数の定義と、JavaScript 側の値の定義が必要です。数千個の文字列をインポートする Wasm モジュールでは、この影響は大きくなります。
2. これらのバイトも、Wasm モジュールをインスタンス化する前に構文解析に時間がかかります。
3. Wasm モジュールの最適化において、コンパイル時に未使用の文字列定数を削除する場合など、Wasm モジュールと合わせて付随する JavaScript ファイルも変更する必要があり、不便です。

インポート名には任意の Unicode 文字列を使用できるため、開発者は利便性（例えばデバッグ時）のために文字列全体をインポート名にすることがよくあります。上記の Wasm スニペットは次のように書き換えられます。

```wat
(global (import "string_constants" "hello ") externref)
(global (import "string_constants" "world!") externref)
```

付随する `importObject` は次のようになります。

```js
importObject = {
  // …
  string_constants: {
    "hello ": "hello ",
    "world!": "world!",
    // …
  },
};
```

上記のコードを見れば、ブラウザーに定型的なコードの一部を自動化させるのが理にかなっていることがわかります。それこそが、インポートされたグローバル文字列定数機能です。

## インポートされたグローバル文字列定数の使用

ここでは、インポートされたグローバル文字列定数を使用する方法を見ていきます。

### JavaScript API

インポートされたグローバル文字列定数を有効にするには、モジュールのコンパイルまたはインスタンス化のメソッドを呼び出すときに、`compileOptions.importedStringConstants` プロパティを指定します。この値は、Wasm エンジンが自動的に設定するインポートされたグローバル文字列定数のインポート名前空間です。

```js
WebAssembly.compile(bytes, {
  importedStringConstants: "string_constants",
});
```

以上です。インポートオブジェクトに文字列のリストは必要ありません。

`compileOptions` オブジェクトは、次の関数で使用できます。

- [`WebAssembly.compile()`](/ja/docs/WebAssembly/Reference/JavaScript_interface/compile_static)
- [`WebAssembly.compileStreaming()`](/ja/docs/WebAssembly/Reference/JavaScript_interface/compileStreaming_static)
- [`WebAssembly.instantiate()`](/ja/docs/WebAssembly/Reference/JavaScript_interface/instantiate_static)
- [`WebAssembly.instantiateStreaming()`](/ja/docs/WebAssembly/Reference/JavaScript_interface/instantiateStreaming_static)
- [`WebAssembly.validate()`](/ja/docs/WebAssembly/Reference/JavaScript_interface/validate_static)
- [`WebAssembly.Module()`](/ja/docs/WebAssembly/Reference/JavaScript_interface/Module/Module) コンストラクター

### WebAssembly モジュールの機能

WebAssembly モジュール側では、JavaScript の `importedStringConstants` に指定したものと同じ名前空間を指定して、文字列リテラルをインポートできるようになりました。

```wat
(global $h (import "string_constants" "hello ") externref)
(global $w (import "string_constants" "world!") externref)
```

Wasm エンジンは、`string_constants` 名前空間内のインポートされたグローバル変数をすべて調べ、指定された各インポート名と同じ文字列を作成します。

### 名前空間の選択について

上記の例では、説明のために `"string_constants"` をインポートされたグローバル文字列の名前空間として使用しています。しかし、本番環境ではモジュールのファイルサイズを小さくするため、空文字列 (`""`) を使用することを推奨します。名前空間は文字列リテラルごとに繰り返されるため、実際のモジュールでは数千個になることがあり、節約できるサイズは大きくなり得ます。

すでに `""` 名前空間を別の目的で使用している場合は、文字列には `"s"`、`"'"`、`"#"` などの一文字の名前空間の使用を検討してください。

名前空間の選択は、通常、Wasm モジュールを生成するツールチェーンの作成者が行います。`.wasm` ファイルを取得し、JavaScript に埋め込む段階では、この名前空間を自由に選べなくなります。.wasm ファイルが期待する名前空間を使用しなければなりません。

## インポートされたグローバル文字列の例

インポートされたグローバル文字列を使用する例を[ライブで確認](https://mdn.github.io/webassembly-examples/js-builtin-examples/instantiate/)できます。ブラウザーの JavaScript コンソールを開いて、例の出力を確認してください。この例では、Wasm モジュール内でインポートされた 2 つの文字列を連結し、結果をコンソールに出力する関数を定義し、エクスポートしてから、JavaScript からエクスポートされた関数を呼び出します。

この例の JavaScript を次に示します。インポートされたグローバル文字列を有効にするために、`importedStringConstants` をどのように使用したかがわかります。

```js
const importObject = {
  // 通常のインポート
  m: {
    log: console.log,
  },
};

const compileOptions = {
  builtins: ["js-string"], // JavaScript 文字列組込み関数を有効化
  importedStringConstants: "string_constants", // インポートされたグローバル文字列定数を有効化
};

fetch("log-concat.wasm")
  .then((response) => response.arrayBuffer())
  .then((bytes) => WebAssembly.instantiate(bytes, importObject, compileOptions))
  .then((result) => result.instance.exports.main());
```

WebAssembly モジュールコードのテキスト表現は次のようになります。指定された名前空間から 2 つの文字列をインポートし、後に `$concat` 関数で使用している点に注目してください。

```wat
(module
  (global $h (import "string_constants" "hello ") externref)
  (global $w (import "string_constants" "world!") externref)
  (func $concat (import "wasm:js-string" "concat")
    (param externref externref) (result (ref extern)))
  (func $log (import "m" "log") (param externref))
  (func (export "main")
    (call $log (call $concat (global.get $h) (global.get $w))))
)
```

> [!NOTE]
> この例は JavaScript の文字列組込み関数も使用しています。詳しくは [WebAssembly JavaScript 組込み関数](/ja/docs/WebAssembly/Guides/JavaScript_builtins) を参照してください。上記の例の詳細なウォークスルーも掲載されています。

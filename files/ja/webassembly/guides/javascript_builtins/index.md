---
title: WebAssembly JavaScript 組込み関数
slug: WebAssembly/Guides/JavaScript_builtins
l10n:
  sourceCommit: d50a52075711e21da27bce5ee24f6334b56cf0f3
---

WebAssembly JavaScript 組込み関数は、JavaScript 操作に相当する Wasm の機能です。JavaScript と WebAssembly の値および呼び出し規約との橋渡しをする JavaScript のグルーコードをインポートすることなく、Wasm モジュール内で JavaScript の機能を使用できます。

この記事では、組込み関数の仕組み、利用可能な組込み関数、使用例を説明します。

## JavaScript 関数のインポートに伴う問題

多くの JavaScript の機能では、通常のインポートでも問題なく動作します。しかし、{{jsxref("String")}}、{{jsxref("ArrayBuffer")}}、{{jsxref("Map")}} などのプリミティブ向けのグルーコードをインポートすると、パフォーマンスのオーバーヘッドが大きくなります。このような場合、WebAssembly およびそのコンパイル対象となるほとんどの言語では、通常のインポート関数が行う間接的な関数呼び出しではなく、密なインライン操作のシーケンスが必要です。

具体的には、JavaScript から WebAssembly モジュールに関数をインポートすると、次の理由でパフォーマンス上の問題が発生します。

- 既存の API では、WebAssembly の関数 `import` 呼び出しでは `undefined` のままとなる [`this`](/ja/docs/Web/JavaScript/Reference/Operators/this) 値の違いを処理するために変換が必要です。
- 一部のプリミティブでは [`===`](/ja/docs/Web/JavaScript/Reference/Operators/Strict_equality) や [`<`](/ja/docs/Web/JavaScript/Reference/Operators/Less_than) などの JavaScript 演算子を使用しますが、これらはインポートできません。
- JavaScript の関数の多くは、受け入れる値の型に対して非常に寛容です。可能な限りこれらのチェックや強制変換を取り除くために、WebAssembly の型システムを活用することが望まれます。

これらの問題を考えると、{{jsxref("String")}} プリミティブなど既存の JavaScript 機能に対応する組込み関数を定義する方が、インポートして間接的な関数呼び出しに依存するより簡単で、パフォーマンスも向上します。

## 利用可能な WebAssembly JavaScript 組込み関数

以下の節で利用可能な組込み関数について説明します。将来、他の組込み関数にも対応する可能性があります。

### 文字列操作

利用可能な {{jsxref("String")}} 組込み関数は次の通りです。

- [`"wasm:js-string" "cast"`](https://github.com/WebAssembly/js-string-builtins/blob/main/proposals/js-string-builtins/Overview.md#wasmjs-string-cast)
  - : 指定された値が文字列でない場合はエラーを発生させます。概ね次のコードと同じです。

    ```js
    if (typeof obj !== "string") throw new WebAssembly.RuntimeError();
    ```

- [`"wasm:js-string" "compare"`](https://github.com/WebAssembly/js-string-builtins/blob/main/proposals/js-string-builtins/Overview.md#wasmjs-string-compare)
  - : 2 つの文字列値を比較して順序を決定します。第一の文字列が第二の文字列より[小さい](/ja/docs/Web/JavaScript/Reference/Operators/Less_than)場合は `-1`、第一の文字列が第二の文字列より[大きい](/ja/docs/Web/JavaScript/Reference/Operators/Greater_than)場合は `1`、文字列が[厳密に等しい](/ja/docs/Web/JavaScript/Reference/Operators/Strict_equality)場合は `0` を返します。
- [`"wasm:js-string" "concat"`](https://github.com/WebAssembly/js-string-builtins/blob/main/proposals/js-string-builtins/Overview.md#wasmjs-string-concat)
  - : {{jsxref("String.prototype.concat()")}} と同等です。
- [`"wasm:js-string" "charCodeAt"`](https://github.com/WebAssembly/js-string-builtins/blob/main/proposals/js-string-builtins/Overview.md#wasmjs-string-charcodeat)
  - : {{jsxref("String.prototype.charCodeAt()")}} と同等です。
- [`"wasm:js-string" "codePointAt"`](https://github.com/WebAssembly/js-string-builtins/blob/main/proposals/js-string-builtins/Overview.md#wasmjs-string-codepointat)
  - : {{jsxref("String.prototype.codePointAt()")}} と同等です。
- [`"wasm:js-string" "equals"`](https://github.com/WebAssembly/js-string-builtins/blob/main/proposals/js-string-builtins/Overview.md#wasmjs-string-equals)
  - : 2 つの文字列値を[厳密等価](/ja/docs/Web/JavaScript/Reference/Operators/Strict_equality)で比較し、等しい場合は `1`、等しくない場合は `0` を返します。
    > [!NOTE]
    > `"equals"` 関数は、`null` 入力に対して例外を発生させない唯一の文字列組込み関数です。そのため、Wasm モジュールではこの関数を呼び出す前に `null` 値を確認する必要はありません。その他の関数では `null` 入力を適切に処理する方法がないため、例外を発生させます。
- [`"wasm:js-string" "fromCharCode"`](https://github.com/WebAssembly/js-string-builtins/blob/main/proposals/js-string-builtins/Overview.md#wasmjs-string-fromcharcode)
  - : {{jsxref("String.fromCharCode()")}} と同等です。
- [`"wasm:js-string" "fromCharCodeArray"`](https://github.com/WebAssembly/js-string-builtins/blob/main/proposals/js-string-builtins/Overview.md#wasmjs-string-fromcharcodearray)
  - : `i16` 値の Wasm 配列から文字列を作成します。
- [`"wasm:js-string" "fromCodePoint"`](https://github.com/WebAssembly/js-string-builtins/blob/main/proposals/js-string-builtins/Overview.md#wasmjs-string-fromcodepoint)
  - : {{jsxref("String.fromCodePoint()")}} と同等です。
- [`"wasm:js-string" "intoCharCodeArray"`](https://github.com/WebAssembly/js-string-builtins/blob/main/proposals/js-string-builtins/Overview.md#wasmjs-string-intocharcodearray)
  - : 文字列の文字コードを `i16` 値の Wasm 配列に書き込みます。
- [`"wasm:js-string" "length"`](https://github.com/WebAssembly/js-string-builtins/blob/main/proposals/js-string-builtins/Overview.md#wasmjs-string-length)
  - : {{jsxref("String.prototype.length")}} と同等です。
- [`"wasm:js-string" "substring"`](https://github.com/WebAssembly/js-string-builtins/blob/main/proposals/js-string-builtins/Overview.md#wasmjs-string-substring)
  - : {{jsxref("String.prototype.substring()")}} と同等です。
- [`"wasm:js-string" "test"`](https://github.com/WebAssembly/js-string-builtins/blob/main/proposals/js-string-builtins/Overview.md#wasmjs-string-test)
  - : 指定された値が文字列でない場合は `0`、文字列の場合は `1` を返します。概ね次のコードと同じです。

    ```js
    typeof obj === "string";
    ```

## 組込み関数はどのように使用しますか？

組込み関数は、JavaScript からインポートされた関数と同様の方法で動作します。ただし、予約済み名前空間 (`wasm:`) で定義された JavaScript 操作を実行する標準の Wasm 関数に相当するものを使用します。このため、ブラウザーは組込み関数に対して最適なコードを予測して生成できます。この節では、組込み関数の使用方法を要約します。

### JavaScript API

組込み関数は、モジュールのコンパイルまたはインスタンス化のメソッドを呼び出すときに、引数として `compileOptions.builtins` プロパティを指定することで、コンパイル時に有効になります。この値は、有効にする組込み関数のセットを識別する文字列の配列です。

```js
WebAssembly.compile(bytes, { builtins: ["js-string"] });
```

`compileOptions` オブジェクトは、次の関数で使用できます。

- [`WebAssembly.compile()`](/ja/docs/WebAssembly/Reference/JavaScript_interface/compile_static)
- [`WebAssembly.compileStreaming()`](/ja/docs/WebAssembly/Reference/JavaScript_interface/compileStreaming_static)
- [`WebAssembly.instantiate()`](/ja/docs/WebAssembly/Reference/JavaScript_interface/instantiate_static)
- [`WebAssembly.instantiateStreaming()`](/ja/docs/WebAssembly/Reference/JavaScript_interface/instantiateStreaming_static)
- [`WebAssembly.validate()`](/ja/docs/WebAssembly/Reference/JavaScript_interface/validate_static)
- [`WebAssembly.Module()`](/ja/docs/WebAssembly/Reference/JavaScript_interface/Module/Module) コンストラクター

### WebAssembly モジュールの機能

WebAssembly モジュール側では、`compileOptions` オブジェクトで指定された組込み関数を `wasm:` 名前空間からインポートできるようになりました（この場合は [`concat()`](/ja/docs/Web/JavaScript/Reference/Global_Objects/String/concat) 関数です。[組込み関数の定義](https://github.com/WebAssembly/js-string-builtins/blob/main/proposals/js-string-builtins/Overview.md#wasmjs-string-concat)も参照してください）。

```wat
(func $concat (import "wasm:js-string" "concat")
    (param externref externref) (result (ref extern)))
```

## 組込み関数の機能検出

組込み関数を使用すると、それらが存在しない場合より型チェックが厳しくなります。組込み関数のインポートには特定のルールが適用されるためです。

したがって、組込み関数の機能検出コードを書くには、機能が存在する場合は_不正_になり、存在しない場合は_有効_になるモジュールを定義します。その後、検証が失敗した場合に対応を示すため `true` を返します。この目的を達成する基本的なモジュールは次の通りです。

```wat
(module
  (function (import "wasm:js-string" "cast")))
```

組込み関数がない場合、このモジュールは有効です。任意のシグネチャを持つ関数（この場合は引数も返値もありません）をインポートできるためです。組込み関数がある場合、このモジュールは不正です。特殊扱いされる `"wasm:js-string" "cast"` 関数には特定のシグネチャ（`externref` 引数と、null 非許容の `(ref extern)` 返値）が必要になるためです。

[`validate()`](/ja/docs/WebAssembly/Reference/JavaScript_interface/validate_static) メソッドでこのモジュールを検証できますが、`!` 演算子によって結果が反転される点に注意してください。モジュールが_不正_である場合、組込み関数が対応されていることを示します。

```js
const compileOptions = {
  builtins: ["js-string"],
};

fetch("module.wasm")
  .then((response) => response.arrayBuffer())
  .then((bytes) => WebAssembly.validate(bytes, compileOptions))
  .then((result) => console.log(`Builtins available: ${!result}`));
```

上記のモジュールコードは非常に短いため、モジュールをダウンロードする代わりにリテラルバイトを検証するだけでも構いません。機能検出関数は次のようになります。

```js
function JsStringBuiltinsSupported() {
  let bytes = new Uint8Array([
    0, 97, 115, 109, 1, 0, 0, 0, 1, 4, 1, 96, 0, 0, 2, 23, 1, 14, 119, 97, 115,
    109, 58, 106, 115, 45, 115, 116, 114, 105, 110, 103, 4, 99, 97, 115, 116, 0,
    0,
  ]);
  return !WebAssembly.validate(bytes, { builtins: ["js-string"] });
}
```

> [!NOTE]
> 多くの場合、組込み関数の機能検出には代替手段があります。別の方法として、組込み関数と一緒に通常のインポートを用意することができます。対応ブラウザーでは代替インポートは無視されます。

## 組込み関数の例

組込み関数の使用方法を示すため、基本的ですが完全な例を順を追って見ていきましょう。この例では、Wasm モジュール内に 2 つの文字列を連結して結果をコンソールに出力する関数を定義し、それをエクスポートします。その後、JavaScript からエクスポートされた関数を呼び出します。

参照する例では、ウェブページ上で [`WebAssembly.instantiate()`](/ja/docs/WebAssembly/Reference/JavaScript_interface/instantiate_static) 関数を使用してコンパイルとインスタンス化を処理します。この例やその他の例は、`webassembly-examples` リポジトリーの [`js-builtin-examples`](https://github.com/mdn/webassembly-examples/tree/main/js-builtin-examples) にあります。

以下の手順に従うことで、この例を作成できます。また、[この例をライブで確認](https://mdn.github.io/webassembly-examples/js-builtin-examples/instantiate/)できます。ブラウザーの JavaScript コンソールを開いて、例の出力を確認してください。

### JavaScript

この例の JavaScript を次に示します。ローカルでテストするには、任意の方法（例えば {{htmlelement("script")}} タグ内や `<script src="">` で参照される外部 `.js` ファイル）を使用して、HTML ページに含めてください。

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

この JavaScript は次の処理を行います。

- インスタンス化中に Wasm モジュールへインポートする、名前空間 `"m"` 内の関数 `"log"` を指定する `importObject` を定義します。これは {{domxref("console.log_static", "console.log()")}} 関数です。
- 次のプロパティを含む `compileOptions` オブジェクトを定義します。
  - 文字列組込み関数を有効にする `builtins` プロパティ
  - [インポートされたグローバル文字列定数](/ja/docs/WebAssembly/Guides/Imported_string_constants)を有効にする `importedStringConstants` プロパティ
- {{domxref("Window.fetch", "fetch()")}} を使用して Wasm モジュール (`log-concat.wasm`) を取得し、{{domxref("Response.arrayBuffer")}} を使用してレスポンスを {{jsxref("ArrayBuffer")}} に変換してから、[`WebAssembly.instantiate()`](/ja/docs/WebAssembly/Reference/JavaScript_interface/instantiate_static) を使用して Wasm モジュールをコンパイルし、インスタンス化します。
- Wasm モジュールからエクスポートされた `main()` 関数を呼び出します。

### Wasm モジュール

WebAssembly モジュールコードのテキスト表現は次のようになります。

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

このコードは次の処理を行います。

- JavaScript で指定された `"string_constants"` 名前空間にある、グローバル文字列定数 `"hello "` と `"world!"` をインポートします。これらには `$h` と `$w` という名前が付けられます。
- `wasm:` 名前空間から [`concat`](https://github.com/WebAssembly/js-string-builtins/blob/main/proposals/js-string-builtins/Overview.md#wasmjs-string-concat) 組込み関数をインポートし、名前を `$concat` として、2 つの引数と 1 つの返値を持つように指定します。
- JavaScript の `importObject` オブジェクトで指定された `"m"` 名前空間から、インポートされた `"log"` 関数をインポートし、名前を `$log` として、引数を 1 つ持つように指定します。この例では、通常のインポートと組込み関数の両方を含めて、2 つの方法を比較できるようにしました。
- `"main"` という名前でエクスポートされる関数を定義します。この関数は `$log` を呼び出し、引数として `$concat` 呼び出しを渡します。`$concat` 呼び出しには、引数として `$h` と `$w` のグローバル文字列定数が渡されます。

ローカルの例を動作させるには、次の手順に従います。

1. 上記の WebAssembly モジュールコードを `log-concat.wat` というテキストファイルに保存します。保存先は HTML/JavaScript と同じディレクトリーです。
2. [Binaryen ライブラリー](https://github.com/WebAssembly/binaryen)に含まれる `wasm-as` ツールを使用して、WebAssembly モジュール (`log-concat.wasm`) にコンパイルします（[ビルド手順](https://github.com/WebAssembly/binaryen?tab=readme-ov-file#building)を参照）。これらの例を正常にコンパイルするには、参照型とガベージコレクション (GC) を有効にして `wasm-as` を実行する必要があります。

   ```sh
   wasm-as --enable-reference-types -–enable-gc log-concat.wat
   ```

   または、`--enable-reference-types -–enable-gc` の代わりに `-all` フラグを使用できます。

   ```sh
   wasm-as -all log-concat.wat
   ```

3. [ローカル HTTP サーバー](/ja/docs/Learn_web_development/Howto/Tools_and_setup/set_up_a_local_testing_server#running_a_local_http_server)を使用して、[対応ブラウザー](/ja/docs/WebAssembly/Reference/JavaScript_interface/instantiate_static#browser_compatibility)に例の HTML ページを読み込みます。

結果として、空白のウェブページに `"hello world!"` が JavaScript コンソールへ記録されます。この文字列はエクスポートされた Wasm 関数によって生成されます。ログの記録には JavaScript からインポートされた関数を使用し、元の 2 つの文字列の連結には組込み関数を使用しました。

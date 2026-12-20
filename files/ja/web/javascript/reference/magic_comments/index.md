---
title: マジックコメント
slug: Web/JavaScript/Reference/Magic_comments
l10n:
  sourceCommit: 90b0cce57c2c65e5c320f4cf32add4d8a50fd39c
---

**マジックコメント**（別名、**コメントディレクティブ**、**アノテーション**など）は、特定のエンジン、バンドラー、型チェッカー、デバッガーなど（以下「コンシューマー」）がオプトイン機能を有効にするために認識する、特殊な種類の[コメント](/ja/docs/Web/JavaScript/Reference/Lexical_grammar#comments)です。コメントであるため、それらを理解しないコンシューマーは無視します。この記事では、JavaScript ソースコードでよく使用されるマジックコメントのさまざまな種類と、それらを想定するコンシューマーについて説明します。

通常、マジックコメントがあるかないかで、プログラムの実行時の動作は変わりません。たとえば、実行を最適化したり、静的検査を有効または無効にしたり、追加のメタデータを提供したりする場合があります。これは、実行時の動作を変える文字列である「ディレクティブ」と対照的です。例としては、厳格モードをオプトインするための標準の [`"use strict"`](/ja/docs/Web/JavaScript/Reference/Strict_mode) ディレクティブや、コンポーネントをサーバーサイドとクライアントサイドのどちらで実行するかを決定する React の [`"use server"`](https://react.dev/reference/rsc/use-server) および [`"use client"`](https://react.dev/reference/rsc/use-client) ディレクティブがあります。

通常のコメントとの衝突を避けるため、マジックコメントには先頭の `#` または `@` 文字などの「シジル」を付け、`//# my-setting-name` または `//@ my-setting-name` のようにします。正確な構文はコメントの種類によって異なります。

> [!NOTE]
> この種類の機能には、普遍的な名称はありません。ここで挙げた代替名には微妙な違いがあります。「プラグマ」は通常、ファイルの先頭に置かれ、スクリプト全体についてコンパイラーやエンジンに指示します。「アノテーション」は任意の場所に置くことができ、特定の構造に適用されます。「ディレクティブ」は一般的な用語ですが、JavaScript の `"use strict"` スタイルの規約と混同される場合があります。この記事では、これらの語をすべて同じ意味で使用します。

## コンパイルヒントプラグマ

コンパイルヒントプラグマは、JavaScript エンジンに対して、事前にコードをどのようにコンパイルするかのヒントを与えます。その解釈はエンジンによって異なります。

これは、WICG の提案 [Explicit JavaScript Compile Hints](https://wicg.github.io/explicit-javascript-compile-hints-file-based/) で規定されています。

### 積極的コンパイル

次のプラグマは、現在のスクリプト内のすべての関数を積極的にコンパイルすることを有効にします。

```js
//# allFunctionsCalledOnLoad
```

構文と配置の要件は次のとおりです。

- このコメントは、コードやホワイトスペースよりも前のスクリプトの先頭に置く必要があります（先行できるのは、ほかの行コメントやブロックコメントだけです）。
- コメントは行コメントまたはブロックコメントとして指定できます。
- `#` と `//` または `/*` の間に空白を置いてはいけません。
- `allFunctionsCalledOnLoad` の前後には任意の量のホワイトスペースを置くことができます。

次の例では、マジックコメントは、このファイル内の関数がページ読み込み時に呼び出される可能性が高いことを示しています。

```js
//# allFunctionsCalledOnLoad
function init() {
  console.log("init");
}

init();
```

ヒントがない場合、エンジンは関数のコンパイルを関数が呼び出されるまで遅延させることがあります。

積極的コンパイルには、次の利点があります。

- 二重構文解析を避けます。初期化中、エンジンはすでに「軽量構文解析」を行っており、関数の開始位置と終了位置を把握しています。関数が呼び出されたときに、もう一度完全な構文解析を行う必要があります。関数を積極的にコンパイルできる場合は、別途軽量構文解析を行わず、最初から完全な構文解析を行います。
- 並列化できます。実行中に関数呼び出しによって遅延コンパイルが発生した場合、同期性を維持するためにコンパイルはメインスレッドをブロックする必要があります。スクリプトの読み込みは非同期であるため、構文解析のスケジューリングを効率化でき、スクリプトの取得中に構文解析を行うこともできます。

ただし、一度も呼び出されない関数をコンパイルすると、時間とメモリーを無駄にする可能性があります。パフォーマンスに関するすべてと同様、ベンチマークを行い、さまざまなトレードオフを比較検討する必要があります。良い経験則は、プラグマ自体が示すとおり、関数が読み込み時に呼び出される場合にのみ、このモードを有効にすることです。

関連情報として、v8.dev の [Faster JavaScript Startup with Explicit Compile Hints](https://v8.dev/blog/explicit-compile-hints) を参照してください。

## ソースマップアノテーション

ソースマップアノテーションは、JavaScript コードをソースファイルに関連付け、生成、評価、縮小されたコードのデバッグを容易にします。

これらは、TC39 仕様 [ECMA-426 Source map format](https://tc39.es/ecma426/) で規定されています。

### ソース URL

次のアノテーションは、コード片に URL 識別子を与えます。

```js
//# sourceURL=<url>
```

構文と配置の要件は次のとおりです。

- このコメントは、コードの後にスクリプトの末尾に置く必要があります（その後にほかの行コメント、ホワイトスペース、行末記号を置くことはできます）。
- コメントは行コメントである必要があります。
- シジルには `#` の代わりに `@` を使用できますが、`#` が推奨されます（`//@` は [Internet Explorer プラグマ](#古い条件付きコンパイル)と競合する可能性があります）。
- `sourceURL=<url>` の前後には任意の量のホワイトスペースを置くことができます。
- `<url>` にホワイトスペース文字を含めてはいけません（空白は {{glossary("Percent-encoding", "パーセントエンコーディング")}} を使用し、`%20` にする必要があります）。

ソース URL は、{{jsxref("Global_Objects/eval", "eval()")}} で実行されるコードなど、URL に関連付けられたリソースから生成されないコードで特に便利です。

```js
eval(
  'console.log("Hello"); throw new Error("error");\n//# sourceURL=generated-code.js',
);
```

上記のコードでは、ブラウザーコンソールに次のような出力が生成される場合があります。

```plain
Hello        generated-code.js:1
Uncaught Error: error
    <anonymous> generated-code.js:1
    <anonymous> debugger eval code:1
```

このアノテーションは多くの機能で使用され、主にデバッグに関連付けられます。

- 上記の例のように、コンソールやデバッガーの出力。
- `Error` の {{jsxref("Error/stack", "stack")}} プロパティ。
- `sourceMapURL` の解決。

関連情報として、developer.chrome.com の [naming evaluated code with `sourceURL`](https://developer.chrome.com/docs/devtools/javascript/source-maps#sourceurl) と、Firebug の [Give your eval a name with `//@ sourceURL`](https://web.archive.org/web/20120814122523/http://blog.getfirebug.com/2009/08/11/give-your-eval-a-name-with-sourceurl/) を参照してください。

### ソースマップ URL

次のアノテーションは、生成されたコードを[ソースマップ](/ja/docs/Glossary/Source_map)にリンクします。

```js
//# sourceMappingURL=<url>
```

構文と配置の要件は、`sourceURL` と同じです。

ソースマップ URL は相対 URL にすることができ、その場合は [ECMA 426](https://tc39.es/ecma426/#sec-linking-generated-code) で定義されているとおり、`sourceURL`、`<script>` 要素の `src` 属性、`<script>` 要素を含む文書のオリジンなどを基準に解決できます。また、インラインソースマップを含む `data:` URL にすることもできます。HTTP の {{HTTPHeader("SourceMap")}} ヘッダーは、このコメントより優先されます。

デバッガーはマップを使用して元のソースを表示し、縮小されたバンドルにブレークポイントを対応付けることができます。エディターでの定義への移動や参照の検索にも便利です。

ビルドツール（バンドラー、トランスパイラーなど）は、マップとともにこのコメントをコンパイル済み出力に生成します。通常の開発者が手書きする必要はありません。

## バンドラーアノテーション

バンドラー、ミニファイツール、トランスパイラーは、マジックコメントを使用してコード生成、最適化、依存関係の処理を制御します。これらのアノテーションは、出力を実行する JavaScript エンジンではなく、ビルド時に処理されます。

仕様はなく、バンドラーが独自のアノテーションを考案することもあります。この記事では、人気がありある程度広く対応されているアノテーションの一部のみを説明します。バンドラーが特定のアノテーションに対応しているかは、そのバンドラー自身のドキュメントで確認する必要があります。

### ツリーシェイク

`/*#__PURE__*/` および `/*@__PURE__*/` アノテーションは、特定の関数呼び出しまたはコンストラクター呼び出しを、結果が使用されない場合に削除しても安全なものとしてマークします。

```js
function createPoint(x, y) {
  return { x, y };
}

const point = /*#__PURE__*/ createPoint(1, 2);
```

> [!NOTE]
> これは関数型プログラミングの意味での純粋性を示すものではありません。結果がランダムだったり、外部状態に依存したりする場合があります。ただし、削除しても重要な方法でアプリケーションの動作が変わらない限り、純粋であるとアノテーションできます。

アノテーションがない場合、結果の変数 `point` が使用されなくても、バンドラーは関数呼び出しを保持する必要がある場合があります。

```js
// -- コンパイル出力 --
function createPoint(x, y) {
  return { x, y };
}

createPoint(1, 2);
```

アノテーションがある場合、バンドラーは関数呼び出しを完全に削除でき、`createPoint()` のほかの呼び出しがなければ関数定義も削除できます。誤ったアノテーションを付けると、必要な動作が削除される可能性があります。

アノテーションは特定の関数呼び出しに適用されます。引数式を評価する副作用は別に判定されます。例えば次のようになります。

```js
/*#__PURE__*/ createPoint(1, getY());
```

この例では、`createPoint()` 呼び出しは純粋であり、バンドラーは `1` の評価に副作用がないことを把握しています。しかし、`getY()` が純粋か判定できないため、出力には `getY()` 呼び出しが含まれます（`createPoint()` 呼び出しも保持される場合があります）。すべてを省略するには、各関数呼び出しを個別にアノテーションする必要があります。

```js
/*#__PURE__*/ createPoint(1, /*#__PURE__*/ getY());
```

関連情報として、[esbuild の純粋アノテーション](https://esbuild.github.io/api/#pure)と [Terser のアノテーション](https://terser.org/docs/miscellaneous/#annotations)を参照してください。

一部のバンドラーは、関数宣言または関数を含む対応している変数宣言をアノテーションする `/*#__NO_SIDE_EFFECTS__*/` および `/*@__NO_SIDE_EFFECTS__*/` にも対応しており、その関数への呼び出しを副作用なしとして扱えます。

```js
/*#__NO_SIDE_EFFECTS__*/
function createPoint(x, y) {
  return { x, y };
}
```

関連情報として [Rollup のツリーシェイクアノテーション](https://rollupjs.org/configuration-options/#treeshake-annotations)を参照してください。

### ミニファイ

適用すると危険な場合がある重要なミニファイ手法が、インライン展開とプロパティ難読化の 2 つあります。インライン展開は関数呼び出しを関数本体で直接置き換え、プロパティ難読化はプロパティ名を短い文字列に置き換えます。

特定の関数呼び出しでインライン展開をオプトインまたはオプトアウトするには、`/*@__INLINE__*/` および `/*@__NOINLINE__*/` を使用できます。考慮すべき事項は次のとおりです。

- インライン展開は、スタックフレームのプッシュおよびポップを避けられるため、呼び出しのパフォーマンスを向上させる場合があります。ただし、エンジン自体にもインライン展開機能があり、ソースレベルでのインライン展開は予測できない形でエンジンの判断を変える場合があります。
- インライン展開では、関数が一度しか使用されない場合はバンドルサイズを縮小でき、多く使用される場合は増加させる場合があります。最小化ツールは通常、バンドルサイズを最適化する判断をします。

プロパティ難読化中、最小化ツールはプロパティ名をグローバルに短い文字列に置き換えます（異なるプロパティ名は区別したまま）。オブジェクトは外部からアクセスされる可能性がある（外部関数に渡される、エクスポートされた関数から返されるなど）ため、これは安全ではなく、通常はオプトインで行われます。難読化をオプトインする場合は、アンダースコアで始まる名前など、内部であることがわかっている名前パターンに難読化を限定することを検討してください。

`/*@__KEY__*/` アノテーションは、名前を変更するプロパティ名として文字列リテラルをマークします。デフォルトでは、最小化ツールが確認できるのは特定の構文だけであるため、任意の関数に渡される文字列は明示的にマークする必要があります。

```js
const record = { _internalValue: 42 };
Object.getOwnPropertyDescriptor(record, /*@__KEY__*/ "_internalValue");
```

`/*@__MANGLE_PROP__*/` アノテーションは、特定のプロパティまたはクラスフィールドに対して難読化を明示的に有効にできます。

関連情報として [Terser のアノテーション](https://terser.org/docs/miscellaneous/#annotations)を参照してください。

### JSX 変換

JSX トランスパイラーは、ファイルレベルのプラグマを使用して、JSX を JavaScript に変換する方法を選択します。例えば次のとおりです。

```jsx
/** @jsxRuntime automatic */
/** @jsxImportSource preact */

const heading = <h1>Hello</h1>;
```

これは次のコードを生成します。

```js
import { jsx as _jsx } from "preact/jsx-runtime";

const heading = _jsx("h1", {
  children: "Hello",
});
```

これらの設定はトランスパイラーでグローバルに構成できます。プラグマは、特定のファイルで異なる設定を使用する場合にのみ必要です。

関連情報として、[Babel の JSX 変換](https://babeljs.io/docs/babel-plugin-transform-react-jsx/)と [esbuild の JSX 設定](https://esbuild.github.io/api/#jsx)を参照してください。

## 静的チェッカーディレクティブ

静的チェッカーと関連する開発ツールも、コメントを構成またはメタデータとして解釈します。例をいくつか示します。

- **JSDoc**: `@type` や `@param` などの [JSDoc アノテーション](https://www.typescriptlang.org/docs/handbook/jsdoc-supported-types.html)は型情報を提供します。また、ポップアップの説明などのエディター機能を支えます。
- **TypeScript (`tsc`)**: [`// @ts-check` および `// @ts-nocheck`](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-3.html#errors-in-js-files-with---checkjs)は、JavaScript ファイルの型チェックを有効または無効にします。`// @ts-ignore` は次の行の診断を抑制し、[`// @ts-expect-error`](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-9.html#-ts-expect-error-comments) は抑制するエラーがない場合にもエラーを報告します。
- **ESLint**: `/* eslint no-console: "warn" */` などの[構成コメント](https://eslint.org/docs/latest/use/configure/rules)はルールを構成し、`// eslint-disable-next-line no-console` は次の行のルールを抑制します。
- **Prettier**: [`// prettier-ignore`](https://prettier.io/docs/ignore#javascript)は、次の構文ノードを整形の対象外にします。
- **Flow**: [`// @flow`](https://flow.org/en/docs/getting-started/)はファイルの型チェックを有効にします。`/*: number */` などの[コメント型](https://flow.org/en/docs/types/comments/)は、JavaScript コメント内に型構文を埋め込みます。

## 古い条件付きコンパイル

> [!WARNING]
> この節では、IE 固有の仕組みについて説明します。IE 自体と同様、現在は廃止されていますが、古いコードで見かける場合があり、言語設計にも影響を与え続けています。たとえば、`//@ sourceMapURL` よりも `//# sourceMapURL` が推奨される理由です。歴史的関心のために残されています。

Internet Explorer の JScript エンジンは、特別にマークされたコメント内のコードを解釈できる、廃止された標準外の仕組みである「条件付きコンパイル」に対応していました。最適化のヒントやデバッグメタデータとは異なり、これらのコメントは実行されるコードを変更できました。

`@cc_on` 文は条件付きコンパイルを有効にしました。`@set` 文は条件付きコンパイル変数を定義し、`@if`、`@elif`、`@else`、`@end` はこれらの変数に基づいてコードを選択しました。定義済み変数には、JScript エンジンのバージョンを識別する `@_jscript_version` が含まれます。

```js
var supportsConditionalCompilation = false;
/*@cc_on
  supportsConditionalCompilation = true;
@*/
```

対応するエンジンでは、コメント内の代入が実行されます。その他のエンジンでは、ブロック全体を通常のコメントとして扱い、変数は `false` のままになります。行コメント形式の `//@cc_on` も存在しました。

関連情報として、Microsoft の歴史的な [JScript Conditional Compilation draft](https://archives.ecma-international.org/2007/misc/jscriptconditionalcompilation2.pdf)<sup>(英語)</sup>を参照してください。

---
title: WebAssembly の概要
slug: WebAssembly/Guides/Concepts
l10n:
  sourceCommit: d94a069475826922024db9703cc18f2adca77a3e
---

この記事では、WebAssembly がどのように機能しているか、その目標、解決している問題、ウェブブラウザーの JavaScript エンジン内での動作などの概念について説明します。

## WebAssembly とは何か

WebAssembly（略称: _Wasm_）は、もともとウェブ向けに設計された低レベルのバイトコード形式です。主に手作業で記述することを意図したものではなく、C、C++、Rust などのソース言語の効果的なコンパイルターゲットとして設計されています。

これはウェブプラットフォームに大きな影響を与えます。複数の言語で記述されたコードをネイティブに近い速度でウェブ上で実行する方法を提供し、これまでウェブ上で実行できなかったクライアントアプリケーションをウェブ上で動作できるようにします。

さらに、WebAssembly コードを作成する方法を知らなくても、その機能を利用できます。WebAssembly モジュールはウェブ（または Node.js）アプリにインポートし、WebAssembly の関数を JavaScript 経由で使用できるように公開できます。JavaScript フレームワークでは、WebAssembly を使用することで大幅なパフォーマンス向上と新しい機能を実現しながら、ウェブ開発者が機能を簡単に利用できるようにできます。

## WebAssembly の目標

WebAssembly は [W3C WebAssembly Community Group](https://www.w3.org/community/webassembly/) 内で策定されるオープン標準であり、次の目標を持っています。

- 高速で、高効率であり、ポータブルであること — WebAssembly のコードは、[共通ハードウェア対応環境](https://webassembly.org/docs/portability/#assumptions-for-efficient-execution)を活用することで、異なるプラットフォーム間でネイティブに近い速度で実行できます。
- 可読性がありデバッグ可能であること — WebAssembly は低レベルのアセンブリー言語ですが、人間が読めるテキスト形式があり、コードを手作業で記述、表示、デバッグできます。
- 安全であること — WebAssembly は、安全なサンドボックス化された実行環境で動作するように仕様化されています。他のウェブコードと同様に、ブラウザーのオリジン間ポリシーと権限ポリシーを適用します。
- ウェブを破壊しないこと — WebAssembly は、他のウェブ技術と協調し、後方互換性を維持するように設計されています。

> [!NOTE]
> WebAssembly はもともとウェブ向けに設計されましたが、ブラウザーや JavaScript 環境外でも多くの用途があります（[ウェブ以外の埋め込み](https://webassembly.org/docs/non-web/)を参照）。

## WebAssembly はウェブプラットフォームにどのように適合するか

ウェブプラットフォームは、次の 2 部分からなると考えられます。

- ウェブアプリのコードを実行する仮想マシン (VM) です。例えば、アプリを動作させる JavaScript コードです。
- ウェブブラウザーや端末の機能を制御して処理を実現するためにウェブアプリが呼び出せる [Web API](/ja/docs/Web/API) の集合です（[DOM](/ja/docs/Web/API/Document_Object_Model)、[CSSOM](/ja/docs/Web/API/CSS_Object_Model)、[WebGL](/ja/docs/Web/API/WebGL_API)、[IndexedDB](/ja/docs/Web/API/IndexedDB_API)、[ウェブオーディオ API](/ja/docs/Web/API/Web_Audio_API)など）。

従来、VM が読み込めるのは JavaScript だけでした。JavaScript は今日ウェブで発生するほとんどの問題を解決するのに十分強力なため、これはうまく機能してきました。しかし、三次元ゲーム、仮想現実、拡張現実、コンピュータービジョン、画像・動画編集、ネイティブパフォーマンスを必要とするその他の分野で JavaScript を使用しようとすると、パフォーマンス上の問題に直面しました（詳しくは [WebAssembly の使用例](https://webassembly.org/docs/use-cases/)を参照）。

加えて、巨大な JavaScript アプリケーションのダウンロード、構文解析、コンパイルにかかるコストは法外になることがあります。モバイルなどリソースが制限されたプラットフォームでは、このパフォーマンスのボトルネックがさらに増幅される可能性があります。

WebAssembly は JavaScript と異なる言語ですが、置き換えを意図しているわけではありません。その代わり、JavaScript を補完し、並べて動作するように設計されており、ウェブ開発者は両方の言語の強みを活用できます。

- JavaScript は高水準の言語であり、ウェブアプリケーションを書くのに十分な柔軟性と表現力があります。動的型付けであること、コンパイル段階を必要としないこと、強力なフレームワーク、ライブラリー、ツールを提供する巨大なエコシステムがあることなど、多くの利点があります。
- WebAssembly は、ネイティブに近いパフォーマンスで動作するコンパクトなバイナリー形式を持つ低レベルのアセンブリー風言語です。C++ や Rust のような低レベルのメモリー管理を行う言語にコンパイルターゲットを提供し、ウェブ上で動作できるようにします。ガベージコレクションによるメモリー管理を行う言語にも対応しています。

ブラウザーで WebAssembly が利用可能になったことで、先ほど説明した仮想マシンは、JavaScript と WebAssembly の 2 種類のコードを読み込んで実行できるようになりました。

必要に応じて異なるコード型は互いを呼び出せます。[WebAssembly JavaScript API](/ja/docs/WebAssembly/Reference/JavaScript_interface) は、エクスポートされた WebAssembly コードを通常呼び出せる JavaScript 関数でラップし、WebAssembly コードは通常の JavaScript 関数をインポートして同期的に呼び出せます。実際、WebAssembly コードの基本単位はモジュールと呼ばれ、WebAssembly モジュールは ES モジュールと多くの点で対称的です。

### WebAssembly の主要概念

ブラウザー上で WebAssembly がどのように動作するかを理解するには、いくつかの主要な概念があります。これらの概念はすべて、[WebAssembly JavaScript API](/ja/docs/WebAssembly/Reference/JavaScript_interface) に 1対1で対応しています。

- **モジュール** (Module): ブラウザーによって実行可能な機械語にコンパイルされた WebAssembly バイナリーを表します。モジュールはステートレスであるため、[`Blob`](/ja/docs/Web/API/Blob) のようにウィンドウやウェブワーカー間で（[`postMessage()`](/ja/docs/Web/API/MessagePort/postMessage) を介して）明示的に共有できます。モジュールは ES モジュールと同様にインポートとエクスポートを宣言します。
- **メモリー** (Memory): WebAssembly の低レベルのメモリーアクセス命令によって読み書きされる線形バイト配列を保持する伸長可能なバッファーです。
- **テーブル** (Table): 安全性と可搬性を維持するため、メモリー内のバイト列として保持できない参照（例えば関数）を格納する伸長可能な配列です。
- **インスタンス** (Instance): メモリー、テーブル、インポートされた値を含む実行時に使用するすべての状態と組み合わせられたモジュールです。インスタンスは、特定のグローバル環境に特定のインポートとともに読み込まれた ES モジュールに似ています。

JavaScript API は、モジュール、メモリー、テーブル、インスタンスを作成する機能を開発者に提供します。WebAssembly インスタンスが与えられると、JavaScript はエクスポートされたオブジェクトを通常の JavaScript 関数として同期的に呼び出せます。また、JavaScript の任意の関数を WebAssembly インスタンスのインポートとして渡すことで、WebAssembly コードから JavaScript 関数を同期的に呼び出せます。

JavaScript は WebAssembly コードのダウンロード、コンパイル、実行を完全に制御できるため、JavaScript 開発者は WebAssembly を単に、パフォーマンスの高い関数を効率的に生成する JavaScript 機能と考えることもできます。

将来的には、（`<script type="module">` と通常の `import` 宣言を使用して）WebAssembly モジュールは[ES モジュールと同様に読み込める](https://github.com/WebAssembly/esm-integration)ようになります。つまり、JavaScript は WebAssembly モジュールを ES モジュールと同じくらい簡単に取得、コンパイル、インポートできるようになります。

## アプリで WebAssembly を使用する方法

冒頭でも説明したように、WebAssembly は主に手作業で記述することを意図したものではありません。通常は、高水準で静的型付けされた言語でコードを書き、コンパイラーを使用して Wasm を出力します。C/C++ アプリケーションでは、[Emscripten](https://emscripten.org/) を使用して実行環境全体を移植することもできます。まれな場合には、テキスト形式 (WAT) を直接記述することもできます。

以下に、これらの選択肢について説明します。

### WebAssembly をターゲットとするコンパイラーの使用

既存の多くのコンパイラーは、Wasm をコンパイルターゲットとして対応しています。例えば、[Clang/LLVM](https://clang.llvm.org/) は `--target=wasm32` を指定することで Wasm を出力できます。[Compiler Explorer](https://godbolt.org/) でコンパイラーとして "WebAssembly Clang" を選択すると、オンラインで試すことができます。なお、このコンパイラーエクスプローラーは実際の WAT とは異なる LLVM の Wasm アセンブリー構文を出力する点に注意してください。

Rust コードを書いて WebAssembly にコンパイルすることもできます。これは Rust WebAssembly Working Group の絶え間ない作業のおかげです。必要なツールチェーンをインストールし、サンプルの Rust プログラムを WebAssembly npm パッケージにコンパイルし、サンプルウェブアプリで使用する方法は、[Rust から WebAssembly へのコンパイル](/ja/docs/WebAssembly/Guides/Rust_to_Wasm)の記事で確認できます。

C や Rust の詳細を学ぶ必要なく、TypeScript のような慣れ親しんだ言語を使って WebAssembly を試したいウェブ開発者にとって、[AssemblyScript](https://www.assemblyscript.org/)が最適な選択肢です。AssemblyScript は TypeScript の厳格な派生型をコンパイルし、Prettier、ESLint、VS Code IntelliSense など、慣れ親しんだ TypeScript 互換ツールを引き続き使用できます。

### C/C++ からの移植

Emscripten はコンパイラー以上のもので、C/C++ コードが呼び出す可能性のあるプラットフォーム API の集合をエミュレートする完全なツールチェーンです。これにより、ブラウザーで実行する場合もアプリケーションの動作を維持できます。Wasm モジュールに加えて、モジュールの読み込みと実行に必要な JavaScript の「グルー」コード、およびコードの結果を表示する HTML 文書も生成できます。

![図: Emscripten は C/C++ ソースコードを Wasm モジュール、JavaScript グルーコードを伴う HTML 文書にコンパイルします。](emscripten-diagram.png)

簡潔に言えば、このプロセスは次のように進みます。

1. Emscripten はまず C/C++ を clang+LLVM に渡します。clang+LLVM は成熟したオープンソースの C/C++ コンパイラーツールチェーンで、例えば macOS の Xcode の一部として提供されています。
2. Emscripten は clang+LLVM のコンパイル結果を Wasm バイナリーに変換します。
3. WebAssembly 単体では、現在 DOM に直接アクセスできず、JavaScript を呼び出すだけです。その JavaScript が Web API を呼び出します。そのため Emscripten は、この処理に必要な HTML と JavaScript グルーコードを生成します。

JavaScript グルーコードは、多くの人が想像するほど簡単な構造ではありません。まず、Emscripten は [SDL](https://en.wikipedia.org/wiki/Simple_DirectMedia_Layer)、[OpenGL](https://en.wikipedia.org/wiki/OpenGL)、[OpenAL](https://en.wikipedia.org/wiki/OpenAL)、[POSIX](https://en.wikipedia.org/wiki/POSIX) の一部など、一般的な C/C++ ライブラリーを実装します。これらのライブラリーは Web API の観点から実装されるため、それぞれ WebAssembly を基盤となる Web API に接続する JavaScript グルーコードを必要とします。

グルーコードの一部は、C/C++ コードで使用される各ライブラリーの機能を実装します。また、先述の WebAssembly JavaScript API を呼び出して Wasm ファイルを取得、読み込み、実行するロジックも含みます。

生成された HTML 文書は JavaScript グルーファイルを読み込み、標準出力を {{htmlelement("textarea")}} に書き出します。アプリケーションが OpenGL を使用する場合、HTML にはレンダリングターゲットとして使用する {{htmlelement("canvas")}} 要素も含まれます。Emscripten の出力を修正して、必要なウェブアプリに変換することは非常に簡単です。

Emscripten の完全なドキュメントは [emscripten.org](https://emscripten.org/) で確認できます。ツールチェーンを実装して独自の C/C++ アプリケーションを Wasm にコンパイルする方法は、[C/C++ を WebAssembly にコンパイルする](/ja/docs/WebAssembly/Guides/C_to_Wasm)で確認できます。

### WebAssembly を直接記述する

独自のコンパイラーやツールを作成したい場合、または実行時に WebAssembly を生成する JavaScript ライブラリーを作成したい場合があります。

物理的なアセンブリー言語と同様に、WebAssembly バイナリー形式にはテキスト表現があります。両者は一対一で対応します。この形式を手作業で記述または生成し、複数の [WebAssembly テキストからバイナリーへの変換ツール](https://webassembly.org/getting-started/advanced-tools/)を使用してバイナリー形式に変換できます。

簡単な手順については、[WebAssembly テキスト形式から Wasm に変換する](/ja/docs/WebAssembly/Guides/Text_format_to_Wasm)の記事を参照してください。

## まとめ

本記事では、WebAssembly が何であるか、なぜ有用なのか、ウェブにどのように適合するか、どのように活用できるかを説明しました。

## 関連情報

- [WebAssembly articles on Mozilla Hacks blog](https://hacks.mozilla.org/category/webassembly/)
- [WebAssembly on Mozilla Research](https://research.mozilla.org/)
- [WebAssembly コードの読み込みと実行](/ja/docs/WebAssembly/Guides/Loading_and_running) — 独自の WebAssembly モジュールをウェブページに読み込む方法を確認できます。
- [WebAssembly JavaScript API の使用](/ja/docs/WebAssembly/Guides/Using_the_JavaScript_API) — WebAssembly JavaScript API のその他の主要な機能の使い方を確認できます。

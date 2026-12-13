---
title: WebAssembly ガイド
short-title: ガイド
slug: WebAssembly/Guides
l10n:
  sourceCommit: e134d50d779647ba26ee41d7bbefc8d3b4e8fba6
---

[WebAssembly](/ja/docs/WebAssembly) ガイドでは、高水準の概念、さまざまな言語からのコンパイル、Wasm バイナリー形式のテキスト表現、WebAssembly の実行方法などのトピックについて説明しています。

- [WebAssembly の概要](/ja/docs/WebAssembly/Guides/Concepts)
  - : この記事では、WebAssembly の動作の背後にある概念、目標、解決する課題、ウェブブラウザーの JavaScript エンジン内での実行方法について説明します。

## WebAssembly のコンパイル

- [新しい C/C++ モジュールの WebAssembly へのコンパイル](/ja/docs/WebAssembly/Guides/C_to_Wasm)
  - : C/C++ のような言語で新しいコードモジュールを作成した場合、[Emscripten](https://emscripten.org/) のようなツールを使用して WebAssembly にコンパイルできます。動作方法を見てみましょう。
- [既存の C モジュールの WebAssembly へのコンパイル](/ja/docs/WebAssembly/Guides/Existing_C_to_Wasm)
  - : WebAssembly の主な使用例の一つは、既存の C ライブラリーのエコシステムを利用して、開発者がウェブ上でそれらを使用できるようにすることです。
- [Rust から WebAssembly へのコンパイル](/ja/docs/WebAssembly/Guides/Rust_to_Wasm)
  - : このチュートリアルでは、Rust プロジェクトを WebAssembly にコンパイルし、既存のウェブアプリケーションで使用する方法を説明します。

## WebAssembly 言語ガイド

- [WebAssembly テキスト形式を理解する](/ja/docs/WebAssembly/Guides/Understanding_the_text_format)
  - : WebAssembly を人間が読み編集できるようにするため、Wasm バイナリー形式にはテキスト表現があります。これは、テキストエディター、ブラウザーの開発者ツールなどの環境で表示するための中間形式です。この記事では、テキスト形式の生の構文、それが表現する基礎となるバイトコード、および JavaScript で Wasm を表現するラッパーオブジェクトとの関係について説明します。
- [WebAssembly テキスト形式からバイナリーへの変換](/ja/docs/WebAssembly/Guides/Text_format_to_Wasm)
  - : WebAssembly には、S 式ベースのテキスト表現があります。これは、テキストエディター、ブラウザーの開発者ツールなどで公開するための中間形式です。この記事では、その仕組みと、利用可能なツールを使用してテキスト形式のファイルを Wasm 形式に変換する方法について簡単に説明します。
- [エクスポートされた WebAssembly 関数](/ja/docs/WebAssembly/Guides/Exported_functions)
  - : エクスポートされた WebAssembly 関数は、JavaScript で WebAssembly 関数が表現される方法です。この記事では、それらについてもう少し詳しく説明します。
- [WebAssembly JavaScript 組込み関数](/ja/docs/WebAssembly/Guides/JavaScript_builtins)
  - : WebAssembly JavaScript 組込み関数は、JavaScript 操作に相当する Wasm の機能です。JavaScript と WebAssembly の値および呼び出し規約との橋渡しを提供するために JavaScript のグルーコードをインポートすることなく、Wasm モジュール内で JavaScript の機能を使用できるようにします。
- [WebAssembly のインポートされたグローバル文字列定数](/ja/docs/WebAssembly/Guides/Imported_string_constants)
  - : WebAssembly のインポートされたグローバル文字列定数は、従来の文字列インポートに伴う定型的なコードの多くを不要にすることで、Wasm モジュール内での JavaScript 文字列の扱いを簡単にします。

## JavaScript API ガイド

- [WebAssembly JavaScript API の使用](/ja/docs/WebAssembly/Guides/Using_the_JavaScript_API)
  - : この記事では、Wasm モジュールの読み込みや、WebAssembly のメモリー、テーブル、グローバルの操作など、WebAssembly JavaScript API の主要な機能の使用方法を説明します。
- [WebAssembly コードの読み込みと実行](/ja/docs/WebAssembly/Guides/Loading_and_running)
  - : JavaScript で WebAssembly を使用するには、最初にコンパイル／インスタンス化の前にモジュールをメモリーに読み込む必要があります。この記事では、WebAssembly バイトコードを取得するために使用できるさまざまな仕組みと、コンパイル、インスタンス化、実行方法を参照できるようにまとめています。

## 関連情報

- [WebAssembly](/ja/docs/WebAssembly)

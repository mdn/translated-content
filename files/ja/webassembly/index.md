---
title: WebAssembly
slug: WebAssembly
l10n:
  sourceCommit: 453a2a29e3e7a3ef64e65acc6121914f54334bc7
---

WebAssembly (Wasm) は、ネイティブに近いパフォーマンスをウェブにもたらす低レベルのアセンブリー風言語です。C/C++、C#、Rust などの言語のコンパイル先として機能し、高性能なコードをブラウザーで直接実行できます。

WebAssembly は JavaScript を補完し、一緒に実行するように設計されています。WebAssembly JavaScript API を使用すると、WebAssembly モジュールを JavaScript アプリに読み込み、両者の間で機能を共有できます。これにより、低レベルの WebAssembly コードを自分で書く必要なく、同じアプリ内で WebAssembly のパフォーマンスと能力、および JavaScript の表現力と柔軟性を活用できます。

## ガイド

[WebAssembly ガイド](/ja/docs/WebAssembly/Guides)では、高水準の概念、さまざまな言語からのコンパイル、Wasm バイナリー形式のテキスト表現、WebAssembly の実行方法などのトピックを扱います。

## API リファレンス

[WebAssembly リファレンス](/ja/docs/WebAssembly/Reference)は、次の節に分かれています。

- [WebAssembly JavaScript インターフェイス](/ja/docs/WebAssembly/Reference/JavaScript_interface)
  - : WebAssembly JavaScript オブジェクトは、WebAssembly に関連するすべての機能の名前空間として動作します。
- [WebAssembly の値の型](/ja/docs/WebAssembly/Reference/Value_types)
  - : さまざまな WebAssembly の値の型です。
- [WebAssembly の定義](/ja/docs/WebAssembly/Reference/Definitions)
  - : 表、型、メモリー、関数など、モジュールの機能を定義するために Wasm で利用できる最上位の定義です。
- [WebAssembly の命令](/ja/docs/WebAssembly/Reference#instructions)
  - : ロジックを処理するために Wasm で利用できる命令です。

## 例

リファレンス文書には、さまざまな機能がどのように動作するかを示すライブサンプルがいくつかあります。追加の例は [webassembly-examples](https://github.com/mdn/webassembly-examples/) リポジトリーにあります。

## 関連情報

- [webassembly.org](https://webassembly.org/)
- [ブラウザーにおける WebAssembly 機能の対応状況](https://webassembly.org/features/?categories=browsers)（2026 年、webassembly.org）
- [W3C WebAssembly Community Group](https://www.w3.org/community/webassembly/)

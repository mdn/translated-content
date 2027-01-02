---
title: Interface （インターフェイス）
slug: Glossary/Interface
l10n:
  sourceCommit: 08307dc08472de976fa0aac34bce0f775f55b272
---

[オブジェクト指向プログラミング](/ja/docs/Glossary/OOP)において、**インターフェイス**は、オブジェクトが公開する{{Glossary("property", "プロパティ")}}と{{Glossary("method", "メソッド")}}の集合を記述するものです。インターフェイスを実装したオブジェクトは、そのようなインターフェイスと相互運用するよう設計された関数や構文に渡されたとき、正しく扱うことができます。通常、インターフェイスは_契約_として扱われます。同じインターフェイスを実装するオブジェクト同士は、これらのプロパティやメソッドの動作以外では、実行時に何の関係もない場合があります。

JavaScript 言語自体もいくつかのインターフェイスを定義しています。たとえば[反復可能](/ja/docs/Web/JavaScript/Reference/Iteration_protocols#the_iterable_protocol)、[thenable](/ja/docs/Web/JavaScript/Reference/Global_Objects/Promise#thenables)、[disposable](/ja/docs/Web/JavaScript/Reference/Global_Objects/Symbol/dispose) で、[スプレッド](/ja/docs/Web/JavaScript/Reference/Operators/Spread_syntax)、[`await`](/ja/docs/Web/JavaScript/Reference/Operators/await)、[`using`](/ja/docs/Web/JavaScript/Reference/Statements/using) などの言語構文と相互運用します。コンパイルや静的型チェックがないため、これらの契約は言語構文としては実体化しておらず、MDN では「プロトコル」とも呼んでいます。

[TypeScript](/ja/docs/Glossary/TypeScript) では、[`interface` 宣言](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#interfaces)によってインターフェイスが作成され、その実装をコンパイル時に強制できます。

ウェブ標準の用語（特に {{Glossary("WebIDL")}}）では、インターフェイスはウェブ {{Glossary("API", "API")}} が提供するオブジェクトの形状を記述します。OOP の意味とは異なり、WebIDL のインターフェイスは実際にはコンストラクター関数とプロトタイプオブジェクトの形で実体化しています。たとえば、`HTMLButtonElement` インターフェイスは {{domxref("HTMLButtonElement")}} コンストラクターと `HTMLButtonElement.prototype` オブジェクト（すべてのインスタンスが継承します）として公開されます。このため WebIDL のインターフェイスは、JavaScript の[クラス](/ja/docs/Web/JavaScript/Reference/Classes)に近い振る舞いをします。インターフェイスは他のインターフェイスを継承でき、{{Glossary("Mixin", "ミックスイン")}}からメンバーを含めることもできます。

## 関連情報

- [クラスの使用](/ja/docs/Web/JavaScript/Guide/Using_classes)
- {{Glossary("WebIDL")}}
- {{Glossary("Mixin")}}
- [WebIDL ファイルに含まれる情報](/ja/docs/MDN/Writing_guidelines/Howto/Write_an_api_reference/Information_contained_in_a_WebIDL_file)
- Wikipedia の [Interface (object-oriented programming)](<https://en.wikipedia.org/wiki/Interface_(object-oriented_programming)>)
- [WebIDL](https://webidl.spec.whatwg.org/) 仕様書

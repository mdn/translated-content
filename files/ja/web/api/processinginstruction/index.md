---
title: ProcessingInstruction
slug: Web/API/ProcessingInstruction
l10n:
  sourceCommit: 58d3bad21ea0eb40b041258dd92f3b14351594c5
---

{{APIRef("DOM")}}

**`ProcessingInstruction`** インターフェイスは[処理命令](https://www.w3.org/TR/xml/#sec-pi)、つまり特定のアプリケーションを対象とする命令を埋め込んだ {{domxref("Node")}} を表します。その命令を認識しないアプリケーションは、その命令を無視することができます。

{{InheritanceDiagram}}

## コンストラクター

- {{domxref("ProcessingInstruction.ProcessingInstruction()")}}
  - : 新しい `ProcessingInstruction` オブジェクトのインスタンスを作成します。

    開発者は `ProcessingInstruction()` コンストラクターを直接呼び出して新しい `ProcessingInstruction` インスタンスを作成することはできません。直接呼び出すと "illegal constructor" エラーが発生します。代わりに {{domxref("document.createProcessingInstruction()")}} メソッドを使用してください。

## インスタンスプロパティ

_親である {{domxref("CharacterData")}}、{{domxref("Node")}}、{{domxref("EventTarget")}} から継承したプロパティがあります。_

- {{domxref("ProcessingInstruction.sheet")}} {{ReadOnlyInline}}
  - : 存在すれば、関連付けられた {{domxref("StyleSheet")}} オブジェクトを返します。なければ `null` を返します。

- {{domxref("ProcessingInstruction.target")}} {{ReadOnlyInline}}
  - : この命令が対象とするアプリケーションを識別する名前です。

## インスタンスメソッド

_親である {{domxref("CharacterData")}}、{{domxref("Node")}}、{{domxref("EventTarget")}} から継承したメソッドもあります。_

- {{domxref("ProcessingInstruction.getAttribute()")}} {{Experimental_Inline}}
  - : 現在のノードから指定した属性の値を取得し、文字列として返します。
- {{domxref("ProcessingInstruction.getAttributeNames()")}} {{Experimental_Inline}}
  - : 現在のノードの属性名を配列で返します。
- {{domxref("ProcessingInstruction.hasAttribute()")}} {{Experimental_Inline}}
  - : 指定した属性が要素にあるかどうかを示す論理値を返します。
- {{domxref("ProcessingInstruction.hasAttributes()")}} {{Experimental_Inline}}
  - : 要素に 1 つ以上の HTML 属性があるかどうかを示す論理値を返します。
- {{domxref("ProcessingInstruction.removeAttribute()")}} {{Experimental_Inline}}
  - : 現在のノードから指定した属性を削除します。
- {{domxref("ProcessingInstruction.setAttribute()")}} {{Experimental_Inline}}
  - : 現在のノードの指定した属性に新しい値を設定します。
- {{domxref("ProcessingInstruction.toggleAttribute()")}} {{Experimental_Inline}}
  - : 指定した要素の論理属性を切り替えます。属性があれば削除し、なければ追加します。

これらのメソッドにより、{{domxref("CharacterData.data", "data")}} 文字列内の属性に簡単にアクセスできます。

## 解説

処理命令は、その名のとおり、文書の処理方法を指定します。XML 文書のスタイルシートや、HTML 文書のプレースホルダー、その他の処理命令を含めることができます。

処理命令は {{domxref("Element", "Element")}} ではなく {{domxref("Node", "Node")}} です。子ノードを持たず、入れ子も発生しません（[パッチ適用の例](#usage_with_template_for_patching)を参照）。そのため、[DOM](/ja/docs/Web/API/Document_Object_Model) の構造を変えません。

当初、`ProcessingInstruction` ノードは XML 文書のみが対応しており、HTML 文書は対応していませんでした。対応していないブラウザーでは、処理命令はコメントとして解釈され、DOM ツリー内で {{domxref("Comment")}} オブジェクトとして表されます。

{{domxref("document.createProcessingInstruction()")}} で作成するのではなく、文書に直接記述する場合は、`<?` と `?>` の区切り記号で囲み、`target` と省略可能な `data` を含めます。例えば、次のようになります。

```xml
<?my-target name="my-name"?>
```

HTML では、末尾の `?` の有無にかかわらず処理命令を記述できます。DOM の解析時に末尾の `?` がなければ、ブラウザーが追加します。そのため、`<?my-target?>` と `<?my-target>` のどちらも有効です。XML はより厳格で、末尾の `?` が必須です。

HTML には後方互換性のため、HTML パーサーでの `target` 名に[さらに制限](https://html.spec.whatwg.org/multipage/parsing.html#processing-instruction-target-state)があります。実質的には `[A-Za-z_][-_A-Za-z0-9]*` に一致する必要があり、一致しない場合はコメントとして処理されます。

処理命令と同じ構文ですが、[XML 宣言](/ja/docs/Web/XML/Guides/XML_introduction#xml_宣言) (`<?xml version="1.0"?>`) は処理命令とはみなされず、DOM に追加されません。

ユーザー定義の処理命令は `"xml"` で始めることはできません。`xml` 接頭辞を持つ処理命令のターゲット名は、XML 仕様書によって特定の標準的な用途のために予約されているからです（例: `<?xml-stylesheet ?>`）。

後方互換性のため、HTML 文書では `target` が `xml` または `xml-stylesheet` の場合、処理命令はコメントとして構文解析されます。これは、元の HTML に含まれている場合も、{{domxref("Element.innerHTML")}} などのメソッドで挿入された場合も同様です。

## 例

### 基本的な使い方

この例では、`target` が `display`、`data` が `table-view` の処理命令を示します。

```xml
<?display table-view?>
```

### XML の予約済みターゲットの例

```xml
<?xml-stylesheet href="styles.css"?>
```

この例では、`target` が `xml-stylesheet`、`data` が `href="styles.css"` の処理命令を示します。

### `<template for>` を使ったパッチ適用

この例では、`<?start>` と `<?end>` の処理命令をプレースホルダーとして使い、後から `<template for>` で内容を埋め込みます。どちらも、末尾の省略可能な `?` を省いています。

```html-nolint
<body>
  <div>
    <?start name="placeholder">
    Loading...
    <?end>
  </div>
  ...
  <template for="placeholder">
    Lorem Ipsum...
  </template>
  ...
</body>
```

この例は、処理命令が子ノードを持たず、入れ子にならないことも示しています。`<?start>` と `<?end>` の処理命令は `<template for>` によって関連付けられていますが、DOM 上では関連付けられていません。そのため、間にある `Loading...` は処理命令の子になりません（インデントされていないことからも分かります）。

### `data` 属性ではなくメソッドを使う

この例では、`createProcessingInstruction()` メソッドを使って処理命令を作成します。次に、{{domxref("CharacterData.data")}} プロパティから取得した処理命令の `data` と、{{domxref("ProcessingInstruction.getAttribute()")}} メソッドから個別に取得した 2 つの属性をログに出力します。

```js
const pi = document.createProcessingInstruction(
  "my-target",
  "my-data1='value1' my-data2='value2'",
);

console.log(pi.data);
console.log(pi.getAttribute("my-data1"));
console.log(pi.getAttribute("my-data2"));
// 出力結果:
// my-data1='value1' my-data2='value2'
// value1
// value2
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [document.createProcessingInstruction()](/ja/docs/Web/API/Document/createProcessingInstruction)
- [DOM API](/ja/docs/Web/API/Document_Object_Model)

---
title: "HTMLFormElement: elements プロパティ"
short-title: elements
slug: Web/API/HTMLFormElement/elements
l10n:
  sourceCommit: ae380dd2b211ab497e064d4074ff81e71cb91a00
---

{{APIRef("HTML DOM")}}

**`elements`** は {{domxref("HTMLFormElement")}} インターフェイスの読み取り専用プロパティで、この {{HTMLElement("form")}} 要素に関連付けられている、列挙可能なすべてのフォームコントロールを {{domxref("HTMLFormControlsCollection")}} として返します。

返された集合の中の特定のフォームコントロールにアクセスするには、添字か要素の `name` または `id` 属性のいずれかを使用します。

HTML 5 より前のバージョンでは、返されるオブジェクトは {{domxref("HTMLCollection")}} でした。`HTMLFormControlsCollection` はこれに基づいています。

これとは別に、{{domxref("HTMLFormElement.length", "length")}} プロパティを使用して、関連付けられているフォームコントロールの数だけを取得できます。指定された文書内のすべてのフォームの一覧は、その文書の {{domxref("Document.forms", "forms")}} プロパティを使用して取得できます。

## 値

フォームに関連付けられているすべての非画像コントロールが入った {{domxref("HTMLFormControlsCollection")}} です。
これは生きた集合です。フォームコントロールがフォームに関連付けられたり、関連付けが解除されたりすると、この集合はその変更を反映するために更新されます。

返されたコレクション内のフォームコントロールは、ツリーの前順、深さ優先の順序に従うことで、文書に現れるのと同じ順序になります。
これは、**ツリー順**と呼ばれます。

以下のフォームコントロールのみが返されます。

- {{HTMLElement("button")}}
- {{HTMLElement("fieldset")}}
- {{HTMLElement("input")}} （ただし、 [`type`](/ja/docs/Web/HTML/Reference/Elements/input#type) が `"image"` であるものは、過去の経緯から除外されています）。
- {{HTMLElement("object")}}
- {{HTMLElement("output")}}
- {{HTMLElement("select")}}
- {{HTMLElement("textarea")}}
- [フォーム関連カスタム要素](https://html.spec.whatwg.org/multipage/custom-elements.html#form-associated-custom-element)

## 例

### 構文の例

この例では、フォームコントロールの一覧を取得する方法と、添字と名前または ID でそのメンバーにアクセスする方法について説明します。

```html
<form id="my-form">
  <label>
    ユーザー名:
    <input type="text" name="username" />
  </label>
  <label>
    フルネーム:
    <input type="text" name="full-name" />
  </label>
  <label>
    パスワード:
    <input type="password" name="password" />
  </label>
</form>
```

```js
const inputs = document.getElementById("my-form").elements;
const inputByIndex = inputs[0];
const inputByName = inputs["username"];
```

### 関連付けられているフォームコントロール

この例では、{{domxref("HTMLFormControlsCollection")}} が、`<form>` 要素内に物理的に入れ子になっているコントロールではなく、フォームに関連付けられているフォームコントロールを含むことを示します。

最初のフォームには、4 個のフォームコントロールがあります。{{htmlelement("fieldset")}} 要素 1 個と {{htmlelement("input")}} 要素 3 個です。{{htmlelement("legend")}} 要素と {{htmlelement("label")}} 要素は、列挙可能なフォームコントロールではありません。2 番目のフォームには、入れ子になっているフォームコントロールが 1 個だけです。{{htmlelement("object")}} 要素です。最初のフォームのすべてのフォームコントロールは、`form` 属性を通じて 2 番目のフォームに関連付けられています。

```html
<form id="fullForm">
  このフォームは一見完全ですが、関連付けられたフォームコントロールはありません
  <fieldset form="sparseForm">
    <legend>これは legend 要素です</legend>
    <label>フォームコントロール: <input form="sparseForm" /></label>
    <label>別のフォームコントロール: <input form="sparseForm" /></label>
    <label>さらに別のフォームコントロール: <input form="sparseForm" /></label>
  </fieldset>
</form>

<form id="sparseForm">
  <object data="lone-form-control.jpg">単独のフォームコントロール</object>
</form>
```

`elements` プロパティを使用して、それぞれのフォームの `HTMLFormControlsCollection` を取得します。

```js
const sparse = document.getElementById("sparseForm").elements;
const full = document.getElementById("fullForm").elements;
```

このコレクションには、別のフォームに入れ子になっていても、どのフォームにも入れ子になっていなくても、フォームに関連付けられている、列挙可能なすべてのフォームコントロールが含まれます。これには、{{HTMLElement("button")}}、{{HTMLElement("fieldset")}}、{{HTMLElement("input")}}、{{HTMLElement("object")}}、{{HTMLElement("output")}}、{{HTMLElement("select")}}、{{HTMLElement("textarea")}}、およびフォーム関連カスタム要素が含まれます。

```js
console.log(`sparse form: ${sparse.length}`); // sparse form: 5
console.log(`full form: ${full.length}`); // full form: 0
```

コレクション内のフォームコントロールは、文書内に現れるのと同じ順序になります。

```js
console.log(`first member: ${sparse[0].tagName}`); // first member: FIELDSET
console.log(`last member: ${sparse[sparse.length - 1].tagName}`); // last member: OBJECT
```

### フォームコントロールへのアクセス

この例では、フォームの要素リストを取得し、そのリストを反復処理して、何らかの処理を行えるように [`"text"`](/ja/docs/Web/HTML/Reference/Elements/input/text) 型の {{HTMLElement("input")}} 要素を探すものです。

```js
const inputs = document.getElementById("my-form").elements;

// フォームコントロールを反復処理
for (const input of inputs) {
  if (input.nodeName === "INPUT" && input.type === "text") {
    // テキスト入力欄を更新
    input.value = input.value.toLocaleUpperCase();
  }
}
```

### フォームの無効化

```js
const inputs = document.getElementById("my-form").elements;

// フォームコントロールを反復処理
for (const input of inputs) {
  // すべてのフォームコントロールを無効化
  input.setAttribute("disabled", "");
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

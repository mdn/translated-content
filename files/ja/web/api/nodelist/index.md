---
title: NodeList
slug: Web/API/NodeList
l10n:
  sourceCommit: 4df1c84eb714ea19f7e5ebaa740d0f00c73d8cb4
---

{{APIRef("DOM")}}

**`NodeList`** オブジェクトは[ノード](/ja/docs/Web/API/Node)の集合であり、 {{domxref("Node.childNodes")}} などのプロパティや {{domxref("document.querySelectorAll()")}} などのメソッドの返値として用いられます。

このインターフェイスは[変更不可リストを作成する試み](https://stackoverflow.com/questions/74630989/why-use-domstringlist-rather-than-an-array/74641156#74641156)であり、すでに使用しているコードを壊さないためにサポートされ続けています。現代の API は JavaScript の[配列](/ja/docs/Web/JavaScript/Reference/Global_Objects/Array)をベースにした型を使用してリスト構造を表現するため、多くの配列メソッドを利用できると同時に、項目を読み取り専用にするなど、追加の意味論を使用します。

このような歴史的な理由が、開発者として `NodeList` を避けるべきだという意味ではありません。開発者自身が `NodeList` オブジェクトを作成することはありませんが、{{domxref("Document.querySelectorAll()")}} などの API から取得します。これらの API は非推奨ではありません。ただし、実際の配列との意味的な違いには注意してください。

`NodeList` は `Array` とは異なりますが、`forEach()` メソッドで反復処理することができます。{{jsxref("Array.from()")}} を使用して、実際の `Array` に変換することもできます。

## 生きた NodeList と静的な NodeList

NodeList には _生きた_ ものと _静的な_ ものの 2 種類のものがありますが、どちらも `NodeList` とみなされます。

ほとんどの場合、`NodeList` は _生きた_ ものになります。DOM が変化すると、自動的に集合が更新されることを意味しています。

例えば、 {{domxref("Node.childNodes")}} は生きています。

```js
const parent = document.getElementById("parent");
let childNodes = parent.childNodes;
console.log(childNodes.length); // "2" と仮定すると
parent.appendChild(document.createElement("div"));
console.log(childNodes.length); // "3" が出力される
```

一方、 `NodeList` が _静的_ である場合があります。この場合は、DOM 内を変更しても集合の内容に影響を与えません。広く使用されている {{domxref("document.querySelectorAll()")}} メソッドは、静的な `NodeList` を返す唯一の APIです。

`NodeList` の各要素に反復処理を行う方法を選択したり、リストの長さをキャッシュしたりする場合は、この違いを考えておくといいでしょう。

## インスタンスプロパティ

- {{domxref("NodeList.length")}} {{ReadOnlyInline}}
  - : `NodeList` に含まれるノードの数です。

## インスタンスメソッド

- {{domxref("NodeList.item()")}}
  - : 指定されたインデックスに対応するリスト内の要素を返します。インデックスが範囲外の場合は `null` を返します。

    `nodeList[i]` のアクセスの代替手段です（この場合、`i` が範囲外の時には `undefined` が返ります）。これは JavaScript 以外の言語による DOM の実装で便利です。

- {{domxref("NodeList.entries()")}}
  - : {{jsxref("Iteration_protocols","イテレーター")}}を返し、これによってコードが集合に含まれているキーと値のペアを走査することができます。 (この場合、キーは 0 から始まる数値で値はノードです。)
- {{domxref("NodeList.forEach()")}}
  - : 指定された関数を `NodeList` の各要素に対して実行し、その要素を関数の引数として渡します。
- {{domxref("NodeList.keys()")}}
  - : {{jsxref("Iteration_protocols", "イテレーター")}}を返し、これによってコードが集合に含まれているキーと値のペアのキーを走査することができます。（この場合、キーは 0 から始まる数値です。）
- {{domxref("NodeList.values()")}}
  - : {{jsxref("Iteration_protocols", "イテレーター")}}を返し、これによってコードが集合に含まれているキーと値のペアの値（ノード）を走査することができます。

## 例

`NodeList` の中のアイテムは、[for](/ja/docs/Web/JavaScript/Reference/Statements/for) ループで走査することができます。

```js
for (let i = 0; i < myNodeList.length; i++) {
  let item = myNodeList[i];
}
```

リストの要素について処理を回すために [`for...in`](/ja/docs/Web/JavaScript/Reference/Statements/for...in) を使用しないでください。`NodeList` のプロパティである要素に加えて、 `length` や `item` プロパティについても処理が適用されるため、 {{domxref("element")}} オブジェクトのみ処理すべきスクリプトではエラーが生じます。また、`for...in` で取得されるプロパティの順番は保証されていません。

[`for...of`](/ja/docs/Web/JavaScript/Reference/Statements/for...of) ループであれば、`NodeList` オブジェクトを正しく反復処理できます。

```js
const list = document.querySelectorAll("input[type=checkbox]");
for (const checkbox of list) {
  checkbox.checked = true;
}
```

ブラウザーは、イテレーターメソッド ({{domxref("NodeList.forEach()", "forEach()")}}) に加え、{{domxref("NodeList.entries()", "entries()")}}、{{domxref("NodeList.values()", "values()")}}、{{domxref("NodeList.keys()", "keys()")}} にも対応しています。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

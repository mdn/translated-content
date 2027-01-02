---
title: CSSRuleList
slug: Web/API/CSSRuleList
l10n:
  sourceCommit: 5f2a755c4fa7d126f85b56fbca90b15c5f039eff
---

{{APIRef("CSSOM")}}

`CSSRuleList` は読み取り専用の {{domxref("CSSRule")}} オブジェクトが順序付けられたコレクションを表します。

`CSSRuleList` オブジェクトは読み取り専用で直接変更できませんが、内容が時間とともに変化することがあるため、生きたオブジェクトと見なされます。

`CSSRule` オブジェクトが返す基礎となるルールを編集するには、{{domxref("CSSStyleSheet")}} のメソッドである {{domxref("CSSStyleSheet.insertRule()")}} および {{domxref("CSSStyleSheet.deleteRule()")}} を使用します。

このインターフェイスは[変更不可のリストを作成する試み](https://stackoverflow.com/questions/74630989/why-use-domstringlist-rather-than-an-array/74641156#74641156)<sup>(英語)</sup>でしたが、すでに使用しているコードが壊れないように、サポートが継続されています。
現代の API は、JavaScript の[配列](/ja/docs/Web/JavaScript/Reference/Global_Objects/Array)を基にした型を使用してリスト構造を表すため、多くの配列メソッドを利用でき、同時に項目を読み取り専用にするなど、その使用に追加の意味論を課しています。

これらの歴史的な理由から、開発者が `CSSRuleList` を避けるべきという意味にはなりません。
`CSSRuleList` オブジェクトを自分で作成するのではなく、{{domxref("CSSStyleSheet.cssRules")}} や {{domxref("CSSKeyframesRule.cssRules")}} などの API から取得します。これらの API は非推奨ではありません。
しかし、実際の配列との意味的な違いには注意してください。

## インスタンスプロパティ

- {{domxref("CSSRuleList.length")}} {{ReadOnlyInline}}
  - : コレクション内の {{domxref("CSSRule")}} オブジェクトの数を表す整数を返します。

## インスタンスメソッド

- {{domxref("CSSRuleList.item()")}}
  - : 単一の {{domxref("CSSRule")}} を取得します。

## 例

以下の例には、3 つのルールを持つスタイルシートがあります。{{domxref("CSSStyleSheet.cssRules")}} を使用すると `CSSRuleList` が返され、それがコンソールに出力されます。

リスト内のルールの数は、{{domxref("CSSRuleList.length")}} を使用してコンソールに出力されます。
{{domxref("CSSRuleList.item")}} の引数に `0` を指定することで、最初の {{domxref("CSSRule")}} を返すことができます。この例では `body` セレクターのルールセットを返します。

### CSS

```css
body {
  font-family:
    system-ui,
    -apple-system,
    sans-serif;
  margin: 2em;
}

.container {
  display: grid;
  grid-template-columns: repeat(auto-fill, 200px);
}

.container > * {
  background-color: #3740ff;
  color: white;
}
```

### JavaScript

```js
let myRules = document.styleSheets[0].cssRules;
console.log(myRules);
console.log(myRules.length);
console.log(myRules[0]);
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`CSSRule`](/ja/docs/Web/API/CSSRule)

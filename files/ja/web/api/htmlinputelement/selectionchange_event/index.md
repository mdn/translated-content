---
title: "HTMLInputElement: selectionchange イベント"
short-title: selectionchange
slug: Web/API/HTMLInputElement/selectionchange_event
l10n:
  sourceCommit: 3869033353873623537ef2d810c1406a7299b49c
---

{{APIRef("Selection API")}}

**`selectionchange`** は[選択 API](/ja/docs/Web/API/Selection) のイベントで、{{HTMLElement("input")}} 要素内のテキストの選択範囲の広がりまたは方向が変化したとき、選択がキャレットであるか文字の範囲であるかにかかわらず発生します。

このイベントはキャンセル不可です。

> [!NOTE]
> 選択範囲をプログラムで変更する場合、例えば {{domxref("HTMLInputElement.setSelectionRange()", "setSelectionRange()")}} を呼び出すと、選択範囲はすぐに更新されますが、`selectionchange` イベントはタスクとしてキューに入れられます。そのリスナーは、現在のスクリプトの実行が終了した後に実行されます。これは、{{domxref("HTMLElement.focus()", "focus()")}} や {{domxref("HTMLElement.click()", "click()")}} によってトリガーされたときにリスナーが同期的に実行される `focus` イベントや `click` イベントとは異なります。

## 構文

このイベント名を {{domxref("EventTarget/addEventListener", "addEventListener()")}} で使用します。

```js-nolint
addEventListener("selectionchange", (event) => { })
```

または、インターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#イベントハンドラープロパティの使用)に代入します。

```js-nolint
onselectionchange = (event) => { }
```

## イベント型

一般的な {{domxref("Event")}} です。

## 例

以下の例は、 {{HTMLElement("input")}} 要素の中にあるテキストの選択状態を取得する方法を示しています。

### HTML

```html
<div>
  こちらにテキストを入力して選択してください:<br /><input
    id="my-text"
    rows="2"
    cols="20" />
</div>
<div>selectionStart: <span id="start"></span></div>
<div>selectionEnd: <span id="end"></span></div>
<div>selectionDirection: <span id="direction"></span></div>
```

### JavaScript

```js
const myInput = document.getElementById("my-text");

myInput.addEventListener("selectionchange", () => {
  document.getElementById("start").textContent = myInput.selectionStart;
  document.getElementById("end").textContent = myInput.selectionEnd;
  document.getElementById("direction").textContent = myInput.selectionDirection;
});
```

### 結果

{{EmbedLiveSample("Examples")}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

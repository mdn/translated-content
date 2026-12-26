---
title: "Element: keyup イベント"
short-title: keyup
slug: Web/API/Element/keyup_event
l10n:
  sourceCommit: 195b87dbb0e63aab27700b606fc96c4cd7982f64
---

{{APIRef("UI Events")}}

**`keyup`** イベントは、キーが離されたときに発生します。

[`keydown`](/ja/docs/Web/API/Element/keydown_event) と `keyup` イベントは、どのキーが押されたかを示すコードを提供し、 `keypress` はどの文字が入力されたかを示します。例えば、小文字の "a" は `keydown` と `keyup` では 65 と報告され、 `keypress` では 97 と報告されます。大文字の "A" は、どのイベントでも 65 と報告されます。

キーボード操作を処理するイベントターゲットは、現在フォーカスされている要素です。これには、{{HTMLElement("input")}}、{{HTMLElement("textarea")}}、[`contentEditable`](/ja/docs/Web/HTML/Reference/Global_attributes/contenteditable) が有効になっている要素、および、{{HTMLElement("a")}}、{{HTMLElement("button")}}、{{HTMLElement("summary")}} など、キーボードで操作できる要素が含まれます。適切な要素にフォーカスが当たっていない場合、イベントターゲットは {{HTMLElement("body")}} またはルートになります。このイベントは[バブリング](/ja/docs/Learn_web_development/Core/Scripting/Event_bubbling)します。{{domxref("Document")}} や {{domxref("Window")}} に到達することがあります。

イベントのターゲットは、異なるキーイベント間で変更されることがあります。例えば、 <kbd>Tab</kbd> キーを押したときの `keydown` のターゲットは、 `keyup` のターゲットとは異なるものになるでしょう。フォーカスが変更されるからです。

キーが離された後にこのイベントが発行されるため、修飾キーのプロパティ（{{domxref("KeyboardEvent/ctrlKey", "ctrlKey")}}、{{domxref("KeyboardEvent/altKey", "altKey")}}、{{domxref("KeyboardEvent/shiftKey", "shiftKey")}}、{{domxref("KeyboardEvent/metaKey", "metaKey")}}）は、キーを離した後の状態を反映します。例えば、<kbd>Control</kbd> キー自体の `keyup` イベントでは `ctrlKey` は `false` です。<kbd>Control</kbd> キーを押したまま別のキーを離すと、そのキーの `keyup` イベントでは `ctrlKey` は `true` です。

## 構文

このイベント名を {{domxref("EventTarget/addEventListener", "addEventListener()")}} で使用してください。

```js-nolint
addEventListener("keyup", (event) => { })
```

または、インターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#onevent_プロパティの使用)に代入します。

```js-nolint
onkeyup = (event) => { }
```

## イベント型

{{domxref("KeyboardEvent")}} です。{{domxref("UIEvent")}} および {{domxref("Event")}} を継承しています。

{{InheritanceDiagram("KeyboardEvent")}}

## 例

### addEventListener による keyup の例

この例では、 {{HtmlElement("input")}} 要素内でキーを離すたびに、 {{domxref("KeyboardEvent.code")}} 値を記録します。

```html-nolint
<input placeholder="ここをクリックして、キーを押して離してください。" size="40" />
<p id="log"></p>
```

```js
const input = document.querySelector("input");
const log = document.getElementById("log");

input.addEventListener("keyup", logKey);

function logKey(e) {
  log.textContent += ` ${e.code}`;
}
```

{{EmbedLiveSample("addEventListener_keyup_example")}}

### keyup イベントと IME

Firefox 65 以降では、CJKT ユーザーのブラウザー間の互換性を高めるために、 [`keydown`](/ja/docs/Web/API/Element/keydown_event) および `keyup` イベントが IME 変換中に発行されるようになりました（[Firefox バグ 354358](https://bugzil.la/354358)）。変換操作中の `keyup` イベントをすべて無視するには、次のようにしてください。

```js
eventTarget.addEventListener("keyup", (event) => {
  if (event.isComposing) {
    return;
  }
  // 何かを行う
});
```

> [!NOTE]
> `keydown` とは異なり、 `keyup` イベントには IME イベントのための特別な {{domxref("KeyboardEvent/keyCode", "keyCode")}} 値がありません。しかし、`keydown` と同様に、IME を開くための最初の文字を入力したときに、`compositionstart` が `keyup` の後に発行されたり、IME を閉じる最後の文字を入力したときに、`compositionend` が `keyup` の前に発行されたりすることがあります。これらの場合、イベントが変換の一部であっても、`isComposing` は false となります。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`input`](/ja/docs/Web/API/Element/input_event)
- [`keydown`](/ja/docs/Web/API/Element/keydown_event)
- [`keypress`](/ja/docs/Web/API/Element/keypress_event)

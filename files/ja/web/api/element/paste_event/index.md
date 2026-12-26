---
title: "Element: paste イベント"
short-title: paste
slug: Web/API/Element/paste_event
l10n:
  sourceCommit: 195b87dbb0e63aab27700b606fc96c4cd7982f64
---

{{APIRef("Clipboard API")}}

[クリップボード API](/ja/docs/Web/API/Clipboard_API) の **`paste`** イベントは、ユーザーがブラウザーのユーザーインターフェイスで「貼り付け」操作を行ったときに発生します。

カーソルが編集可能なコンテキストにある場合（{{HTMLElement("textarea")}} や [`contenteditable`](/ja/docs/Web/HTML/Reference/Global_attributes/contenteditable) 属性が `true` の要素など）、既定のアクションはクリップボードの内容を文書のカーソル位置に挿入します。

このイベントのハンドラーは、イベントの `clipboardData` プロパティにある {{domxref("DataTransfer/getData", "getData()")}} を呼び出すことでクリップボードの中身にアクセスすることができます。

既定の動作を上書きする場合（例えば、別なデータを挿入したりクリップボードの内容を変換したりする場合など）、イベントハンドラーで {{domxref("Event/preventDefault", "event.preventDefault()")}} を使用して既定のアクションをキャンセルした上で、必要なデータを手動で挿入してください。

[合成した](/ja/docs/Web/API/Document_Object_Model/Events#イベントの作成と配信) `paste` イベントを構築して配信することができますが、文書の内容には影響しません。

このイベントは DOMツリーを上方向に {{domxref("Document")}} や {{domxref("Window")}} まで[バブリング](/ja/docs/Learn_web_development/Core/Scripting/Event_bubbling)し、[キャンセル可能](/ja/docs/Web/API/Event/cancelable)かつ[合成可能](/ja/docs/Web/API/Event/composed)です。

## 構文

このイベント名を {{domxref("EventTarget/addEventListener", "addEventListener()")}} で使用してください。

```js-nolint
addEventListener("paste", (event) => { })
```

または、インターフェイスの[イベントハンドラープロパティ](/ja/docs/Web/API/Document_Object_Model/Events#onevent_プロパティの使用)に代入します。

```js-nolint
onpaste = (event) => { }
```

## イベント型

{{domxref("ClipboardEvent")}} です。 {{domxref("Event")}} から継承しています。

{{InheritanceDiagram("ClipboardEvent")}}

## 例

### ライブデモ

#### HTML

```html
<div class="source" contenteditable="true">
  このボックスからテキストをコピーします。
</div>
<div class="target" contenteditable="true">このボックスに貼り付けます。</div>
```

```css hidden
div.source,
div.target {
  border: 1px solid gray;
  margin: 0.5rem;
  padding: 0.5rem;
  height: 1rem;
  background-color: #e9eef1;
}
```

#### JavaScript

```js
const target = document.querySelector("div.target");

target.addEventListener("paste", (event) => {
  event.preventDefault();

  let paste = (event.clipboardData || window.clipboardData).getData("text");
  paste = paste.toUpperCase();
  const selection = window.getSelection();
  if (!selection.rangeCount) return;
  selection.deleteFromDocument();
  selection.getRangeAt(0).insertNode(document.createTextNode(paste));
  selection.collapseToEnd();
});
```

#### 結果

{{ EmbedLiveSample('ライブデモ', '100%', '120px') }}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("Element/cut_event", "cut")}} イベント
- {{domxref("Element/copy_event", "copy")}} イベント

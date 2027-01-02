---
title: "Document: getSelection() メソッド"
short-title: getSelection()
slug: Web/API/Document/getSelection
l10n:
  sourceCommit: 3869033353873623537ef2d810c1406a7299b49c
---

{{APIRef("DOM")}}

**`getSelection()`** は {{domxref("Document")}} インターフェイスのメソッドで、この文書に関連付けられた {{domxref("Selection")}} オブジェクトを返します。このオブジェクトは、ユーザーが選択したテキストの範囲、またはキャレットの現在位置を表します。

## 構文

```js-nolint
getSelection()
```

### 引数

なし。

### 返値

{{domxref("Selection")}} オブジェクト。ただし、文書に[閲覧コンテキスト](/ja/docs/Glossary/Browsing_context)がない場合（例えば、文書に接続されていない {{htmlelement("iframe")}} 内の文書の場合）は `null` です。

## 使用上の注意

{{domxref("Window.getSelection()")}} を呼び出すこともできます。このメソッドは `window.document.getSelection()` と同じ動作をします。

現在の Firefox では、{{htmlelement("textarea")}} 要素や {{htmlelement("input")}} 要素のコンテンツに対して `getSelection()` は動作しません。
回避策として、{{domxref("HTMLInputElement.setSelectionRange()")}} または `selectionStart` プロパティと `selectionEnd` プロパティを使用できます。

_selection_ と _focus_ の違いにも注意してください。{{domxref("Document.activeElement")}} はフォーカスを持つ要素を返します。

## 例

### Selection オブジェクトを取得

```js
const selection = document.getSelection();
const selRange = selection.getRangeAt(0);
// この範囲に対して何かをする

console.log(selection); // Selection オブジェクト
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [選択 API](/ja/docs/Web/API/Selection_API)
- {{domxref("Selection")}}
- {{domxref("Range")}}
- {{domxref("Window.getSelection()")}}
- {{domxref("HTMLInputElement.setSelectionRange()")}}

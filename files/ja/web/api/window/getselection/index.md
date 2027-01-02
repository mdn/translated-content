---
title: "Window: getSelection() メソッド"
short-title: getSelection()
slug: Web/API/Window/getSelection
l10n:
  sourceCommit: 3869033353873623537ef2d810c1406a7299b49c
---

{{APIRef("Selection API")}}

**`getSelection()`** は {{domxref("Window")}} インターフェイスのメソッドで、ウィンドウの文書 ({{domxref("document")}}) に関連付けられた {{domxref("Selection")}} オブジェクトを返します。このオブジェクトは、ユーザーが選択したテキストの範囲またはキャレットの現在位置を表します。

`window.getSelection()` は `window.document.getSelection()` の短縮形です。詳しくは {{domxref("Document.getSelection()")}} を参照してください。

## 構文

```js-nolint
getSelection()
```

### 引数

なし。

### 返値

{{domxref("Selection")}} オブジェクト。ただし、関連付けられた文書に[閲覧コンテキスト](/ja/docs/Glossary/Browsing_context)がない場合（例えば、文書に接続されていない {{htmlelement("iframe")}} 内のウィンドウ）は `null` を返します。

表示されていない {{htmlelement("iframe")}}（例えば、`display: none` が設定されている場合）に対して呼び出すと、Firefox は `null` を返します。一方、ほかのブラウザーは {{domxref("Selection.type")}} が `None` に設定された {{domxref("Selection")}} オブジェクトを返します。

## 例

### Selection オブジェクトを取得

```js
const selection = window.getSelection();
const selRange = selection.getRangeAt(0);
// 選択範囲に対して何らかの処理を行う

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
- {{domxref("Document.getSelection()")}}
- {{domxref("HTMLInputElement.setSelectionRange()")}}

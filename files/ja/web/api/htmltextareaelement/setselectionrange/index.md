---
title: "HTMLTextAreaElement: setSelectionRange() メソッド"
short-title: setSelectionRange()
slug: Web/API/HTMLTextAreaElement/setSelectionRange
l10n:
  sourceCommit: 3869033353873623537ef2d810c1406a7299b49c
---

{{APIRef("HTML DOM")}}

**`setSelectionRange()`** は {{domxref("HTMLTextAreaElement")}} インターフェイスのメソッドで、{{HTMLElement("textarea")}} 要素内の現在のテキスト選択範囲の開始位置と終了位置を設定します。

このメソッドの一般的な情報は、{{domxref("HTMLInputElement.setSelectionRange()")}} を参照してください。

## 構文

```js-nolint
setSelectionRange(selectionStart, selectionEnd)
setSelectionRange(selectionStart, selectionEnd, selectionDirection)
```

### 引数

- `selectionStart`
  - : 選択する最初の文字のゼロから始まるインデックスです。要素の値の長さを超えるインデックスを指定すると、値の末尾を指しているものとみなされます。{{domxref("HTMLTextAreaElement/selectionStart", "selectionStart")}} プロパティを参照してください。
- `selectionEnd`
  - : 選択した最後の文字の次の文字のゼロから始まるインデックスです。要素の値の長さを超えるインデックスを指定すると、値の末尾を指しているものとみなされます。`selectionEnd` が `selectionStart` より小さい場合、両方とも `selectionEnd` の値として扱われます。{{domxref("HTMLTextAreaElement/selectionEnd", "selectionEnd")}} プロパティを参照してください。
- `selectionDirection` {{optional_inline}}
  - : 選択が実行されたと見なされる方向を示す文字列です。{{domxref("HTMLTextAreaElement/selectionDirection", "selectionDirection")}} プロパティを参照してください。取りうる値は次の通りです。
    - `"forward"`
    - `"backward"`
    - `"none"`: 方向が不明または無関係な場合です。デフォルト値です。

### 返値

なし ({{jsxref("undefined")}})。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{HTMLElement("textarea")}}
- {{domxref("HTMLTextAreaElement")}}
- {{domxref("Selection")}}

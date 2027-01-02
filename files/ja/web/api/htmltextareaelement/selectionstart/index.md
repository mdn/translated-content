---
title: "HTMLTextAreaElement: selectionStart プロパティ"
short-title: selectionStart
slug: Web/API/HTMLTextAreaElement/selectionStart
l10n:
  sourceCommit: 3869033353873623537ef2d810c1406a7299b49c
---

{{APIRef("HTML DOM")}}

**`selectionStart`** は {{domxref("HTMLTextAreaElement")}} インターフェイスのプロパティで、{{HTMLElement("textarea")}} 要素内の現在のテキスト選択範囲の開始位置を指定します。

このプロパティに関する一般的な情報は、{{domxref("HTMLInputElement.selectionStart")}} を参照してください。

## 値

ゼロを基点とする、最初に選択された文字のインデックスを表す非負の数値です。テキストが選択されていない場合はキャレットの位置になります。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{HTMLElement("textarea")}}
- {{domxref("HTMLTextAreaElement")}}
- {{domxref("HTMLTextAreaElement.selectionEnd")}}
- {{domxref("HTMLTextAreaElement.selectionDirection")}}
- {{domxref("HTMLTextAreaElement.selectionchange_event", "selectionchange")}} イベント
- {{domxref("HTMLTextAreaElement.select()")}}
- {{domxref("HTMLTextAreaElement.setSelectionRange()")}}
- {{domxref("HTMLTextAreaElement.setRangeText()")}}
- {{domxref("HTMLInputElement.selectionStart")}}
- {{domxref("Selection")}}
- {{cssxref("::selection")}} 擬似要素

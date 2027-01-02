---
title: "`autofocus` グローバル属性"
short-title: autofocus
slug: Web/HTML/Reference/Global_attributes/autofocus
l10n:
  sourceCommit: 9c70c6ff09189cad43d40e241fbd2fe67349c3c2
---

**`autofocus`** [グローバル属性](/ja/docs/Web/HTML/Reference/Global_attributes)は論理属性で、ページ読み込み時、または {{htmlelement("dialog")}} または [`popover`](/ja/docs/Web/HTML/Reference/Global_attributes/popover) 要素内に入れ子になっている場合は、`<dialog>` または popover が表示されたときに要素をフォーカスするかどうかを示します。

```html
<input name="q" autofocus />
```

文書、`<dialog>` 要素、または popover 内では、指定できる要素は 1 つだけです。複数の要素に適用された場合、最初のフォーカス可能な要素にフォーカスが当たります。

> [!NOTE]
> `autofocus` 属性は、フォームコントロールだけでなく、すべての要素に適用されます。例えば、これは [contenteditable](/ja/docs/Web/HTML/Reference/Global_attributes/contenteditable) の領域で使用されるかもしれません。

> [!NOTE]
> ページ読み込み時に、要素を識別する [URI フラグメント識別子](/ja/docs/Web/URI/Reference/Fragment) が指定されている場合、`autofocus` 属性を持つ要素は `autofocus` 属性でフォーカスを受けません。一般的には、フラグメントで示された要素が代わりにフォーカスを受けます。

## アクセシビリティの注意事項

フォームコントロールに自動的にフォーカスを合わせると、画面読み上げ技術を使用する視覚障碍者や認知障碍者を混乱させる可能性があります。`autofocus` が割り当てられている場合、スクリーンリーダーは事前に警告することなく、ユーザーをフォームコントロールに「テレポート」します。

`autofocus` 属性を使用する際には、アクセシビリティに十分配慮してください。コントロールに自動的にフォーカスが当たると、読み込む際にページのスクロールが発生する可能性があります。また、タッチ端末によっては、フォーカスが動的なキーボードを表示させることもあります。スクリーンリーダーはフォーカスを受けたフォームコントロールのラベルをアナウンスしますが、ラベルの前には何もアナウンスしないので、小さな機器にいる目の見えるユーザーは、前のコンテンツによって作成されたコンテキストを同様に見逃してしまうでしょう。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

---
title: "ARIA: document ロール"
short-title: document
slug: Web/Accessibility/ARIA/Reference/Roles/document_role
l10n:
  sourceCommit: 5af4f6e12c119ea0d809b35b3fa3266a0fbe4ef4
---

`document` ロールは、複雑な複合[ウィジェット](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/widget_role)や[アプリケーション](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/application_role)内で、支援技術が読み取りコンテキストを読み取りモードに戻せるフォーカス可能なコンテンツに使用します。

## 解説

`document` ロールは、支援技術のユーザーが読み取りモードで閲覧したいコンテンツを含む最上位のコンテナーに使用します。複雑な複合[ウィジェット](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/widget_role)や[アプリケーション](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/application_role)内のフォーカス可能なセクションに対してのみ有用です。`document` ロールは、支援技術の読み取りコンテキストを読み取りモードに戻します。つまり、`document` ロールは読み取りモードまたは閲覧モードを備えた支援技術に、この要素内のコンテンツを文書モードで読むよう指示します。

```html
<div role="application">
  …
  <div id="InfoText" role="document" tabindex="0">
    <p>ここに情報テキストを記述します。</p>
  </div>
  …
  <button>閉じる</button>
</div>
```

この例は、いくつかのコントロールと情報テキストを含む、フォーカス可能な `<div>` を備えた [application](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/application_role) を示しています。この `<div>` には `document` ロールが設定されており、支援技術のユーザーは Tab キーでフォーカスすると読み取りモードに切り替えられます。

デフォルトでは、ウェブページは文書として扱われます。支援技術 (AT) は新しいウェブページに移動すると、閲覧モードまたは読み取りモードに入ります。このモードは、`widget` ロールや `application` ロールなど、さまざまなロールによって変更できます。`document` ロールを使うと、AT を閲覧モードまたは読み取りモードに戻せます。

一般に、`document` ロールは `application` ロールや、その他の対話的な `widget` ロール内に配置し、支援技術のユーザーが利用できる場合に閲覧モードまたは仮想読み取りモードで読むべき複雑な複合ウィジェットのセクションを示します。

読み取りモードを備えた AT は、`widget` ロールまたは `application` ロールが設定された要素を除くすべての要素で、読み取りモードをデフォルトにします。そのため、`document` ロールは、ウィジェットやアプリケーション内で静的なリッチテキストとして読むべきフォーカス可能な要素にのみ有用です。ウィジェット内でテキストを含む要素に `role="document"` と `tabindex="0"` を追加すると、スクリーンリーダーのユーザーは Tab キーでその文書要素にフォーカスし、読み取りカーソルでテキストを読めます。

支援技術はコンテキストを文書モードに戻し、親要素の動的コンテキスト用に再設定されたコントロールからイベントを横取りする場合があります。これにより、上矢印キーや下矢印キーなどの標準的な入力イベントが再び有効になり、読み取りカーソルを操作できます。

`document` ロールは [`dialog`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/dialog_role) 内では不要です。ダイアログはウィジェットやアプリケーションではなくウィンドウなので、読み取りモードを備えた支援技術は、すでにダイアログのコンテンツにそのモードを使用します。

## キーボード操作

要素がフォーカスを受け取ったときに支援技術が読み取りモードに切り替えられるよう、その要素はフォーカス可能である必要があります。HTML の [`tabindex="0"`](/ja/docs/Web/HTML/Reference/Global_attributes/tabindex) 属性を使うと要素がフォーカス可能になり、タブ順序にも追加されるため、ユーザーはその要素にタブ移動してすぐにコンテンツを読めます。

## 必要な JavaScript 機能

なし。

## ベストプラクティス

`document` ロールを持つ要素は、必ずフォーカス可能にしてください。これには `tabindex="0"` を設定する方法が一般的ですが、その場合、要素はタブ順序にも追加されます。これは、ユーザーがウィジェット内を移動する方法と合わない場合があります。ウィジェットが矢印キーでフォーカスを管理する場合（例: [動き回る `tabindex`](/ja/docs/Web/Accessibility/Guides/Keyboard-navigable_JavaScript_widgets#テクニック_1_動き回る_tabindex)）、ユーザーが文書コンテンツに到達する方法と、その後ウィジェットに戻る方法を把握できるようにしてください。

### 追加の利点

`document` ロールは、スクリーンリーダーの標準コマンドで読むべきコンテンツであることを明確に示し、支援技術の動作を間接的に制御する簡単な方法です。

## 例

例として、Gmail の単一スレッド表示を考えます。Gmail はウェブアプリケーションです。Gmail では、ユーザーエージェントとのやりとりの大半をアプリケーションが制御します。ただし、スレッドの件名を含む先頭の見出しにキーボードフォーカスがある場合、スクリーンリーダーのユーザーは読み取りモードのコマンドを使ってメッセージを読み、展開したり折りたたんだり、操作したりできます。戻るボタンを操作するか、対応するキーを押してフォーカスがメッセージ一覧に戻ると、アプリケーションとの直接操作モードが再び有効になり、ユーザーは矢印キーで一覧内の別のスレッドに移動できます。

## 仕様書

{{Specifications}}

## 関連情報

- [ARIA: `widget` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/widget_role)
- [ARIA: `application` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/application_role)
- [ARIA: `graphics-document` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/graphics-document_role)

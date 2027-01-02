---
title: "ARIA: textbox ロール"
short-title: textbox
slug: Web/Accessibility/ARIA/Reference/Roles/textbox_role
l10n:
  sourceCommit: 5af4f6e12c119ea0d809b35b3fa3266a0fbe4ef4
---

`textbox` ロールは、自由形式のテキストを入力できる要素を識別するために使用します。可能であれば、このロールを使用するのではなく、単一行入力には [`type="text"`](/ja/docs/Web/HTML/Reference/Elements/input/text) を指定した {{HTMLElement("input")}} 要素を、複数行入力には {{HTMLElement("textarea")}} 要素を使用してください。

## 解説

要素に `textbox` ロールがある場合、ブラウザーは支援技術にアクセス可能なテキストボックスイベントを送信し、支援技術はユーザーに通知できます。

既定では単一行入力で、<kbd>Return</kbd> または <kbd>Enter</kbd> を押すとフォームが送信されます。この場合は、HTML の `type="text"` を指定した {{HTMLElement("input")}} 要素を使用することを推奨します。HTML の {{HTMLElement("textarea")}} 要素と同様に改行に対応する複数行テキストボックスを作成するには、`aria-multiline="true"` を設定します。HTML の `contenteditable` 属性を含めると、テキストノードを編集可能になります。

```html
<!-- テキスト入力フィールド -->
<div id="txtboxLabel">5桁の郵便番号を入力してください</div>
<div
  role="textbox"
  contenteditable="true"
  aria-placeholder="5桁の郵便番号"
  aria-labelledby="txtboxLabel"></div>

<!-- 複数行テキスト領域 -->
<div id="txtboxMultilineLabel">記事のタグを入力してください</div>
<div
  role="textbox"
  contenteditable="true"
  aria-multiline="true"
  aria-labelledby="txtboxMultilineLabel"
  aria-required="true"></div>
```

意味を持つ HTML 要素は簡潔で、テキストボックスの機能を対応するために JavaScript を必要としません。

```html
<label for="txtbox">5桁の郵便番号を入力してください</label>
<input type="text" placeholder="5桁の郵便番号" id="txtbox" />

<!-- 複数行テキスト領域 -->
<label for="txtboxMultiline">記事のタグを入力してください</label>
<textarea id="txtboxMultiline" required></textarea>
```

テキストフィールドが読み取り専用の場合は、要素に `aria-readonly="true"` を設定して示します。

### 関連する ARIA プロパティ

- [`aria-activedescendant`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-activedescendant) 属性
  - : 値には、DOM のフォーカスを持つ要素の子孫または [`aria-owns`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-owns) 属性で示される論理的な子孫の ID を指定します。この要素にフォーカスがある場合に、[`combobox`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/combobox_role) のような複合ウィジェットの一部としてその要素がフォーカスされていることを示します。例えば、コンボボックスではテキストボックスにフォーカスが残る場合がありますが、テキストボックス要素の `aria-activedescendant` の値は、テキストボックスが制御するポップアップリストボックスの子孫要素を参照します。この属性はフォーカスが移動するたびにプログラムで更新しなければなりません。
- [`aria-autocomplete`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-autocomplete) 属性
  - : フィールドへのユーザーの入力によって、意図した値の予測を表示できるか、および表示方法を示します。次の値に対応しています。
    - `inline`: キャレットの後に予測されたテキストを挿入します。
    - `list`: 予測されたテキストを値の集合として提示します。
    - `both`: 予測されたテキストを値の集合として提示し、キャレットの後に一つの値を補完するために必要なテキストを挿入します。
    - `none`（既定値）：予測されたテキストを提供しません。

    `list` または `both` が設定されている場合は、[`aria-controls`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-controls) 属性と [`aria-haspopup`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-haspopup) 属性も含める必要があります。`aria-controls` の値は、提案値のリストを含む要素の ID です。また、テキストボックスまたは `combobox` ロールを持つ包含要素のいずれかに、提案値のリストを含む要素のロールに一致する `aria-haspopup` の値を設定します。

- [`aria-multiline`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-multiline) 属性
  - : `aria-multiline="true"` が設定されている場合、支援技術はテキストボックスが複数行入力に対応していることをユーザーに通知します。<kbd>Enter</kbd> または <kbd>Return</kbd> を押すとフォームが送信されるのではなく改行が挿入されることが期待されます。ARIA は要素の動作を変更しません。この機能は開発者が制御しなければなりません。`false` が設定されている場合、または属性が省略されて既定で `false`になる場合は、コントロールは単一行テキストボックスであり、<kbd>Enter</kbd> または <kbd>Return</kbd> を押すとフォームが送信されることが期待されます。

- [`aria-placeholder`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-placeholder) 属性
  - : テキストフィールドに何を入力するかについてのヒント（単語またはフレーズ）をユーザーに示します。ヒントは、サンプル値または期待される書式の簡単な説明であるべきです。この情報をラベルの代わりとして使用するべきではありません。ラベルはフォーカス可能で永続的であり、どのような情報が期待されているかを示して、コントロールへのフォーカスを設定する操作領域を広げます。一方、プレースホルダーテキストは、期待される値の一時的なヒントにすぎず、誤った実装はアクセシビリティを低下させる可能性があります。プレースホルダーは、コントロールの値が空文字列の場合、例えばコントロールが最初にフォーカスを受け取ったときや、ユーザーが以前入力した値を削除したときに表示するべきです。`aria-placeholder` を使用する代わりに、意味を持つ `<input type="text">` または `<textarea>` と `placeholder` 属性を使用してください。
- [`aria-readonly`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-readonly) 属性
  - : ユーザーがテキストフィールドの値を変更できないことを示します。`aria-readonly` を使用する代わりに、意味を持つ `<input type="text">` または `<textarea>` と `readonly` 属性を使用してください。
- [`aria-required`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-required) 属性
  - : フィールドが送信される前に値を指定する必要があることを示します。`aria-required` を使用する代わりに、意味を持つ `<input type="text">` または `<textarea>` と `required` 属性を使用してください。

### キーボード操作

単一行の場合（`aria-multiline` が `false` である場合または使用されていない場合）は、<kbd>Return</kbd> または <kbd>Enter</kbd> キーでフォームを送信します。複数行の場合（`aria-multiline` が `true` である場合）は、<kbd>Return</kbd> または <kbd>Enter</kbd> キーで改行を挿入します。

### 必要な JavaScript 機能

すべてのプロパティとステートに関連する機能を維持し、単一行テキストボックスで <kbd>Enter</kbd> または <kbd>Return</kbd> キーを押したときのフォーム送信を処理する必要があります。

- フォーカスイベントハンドラーと `aria-activedescendant` 属性
  - : テキストボックスとリストボックスで構成されるコンボボックスなどの複合ウィジェットを実装する場合は、ハンドラーを使用して `aria-activedescendant` 属性を管理する必要があります。この手法を使用する前に、対象とするブラウザーが現在対応していることを確認してください。詳細は [`aria-activedescendant` の仕様書](https://w3c.github.io/aria/#aria-activedescendant)を参照してください。

> [!NOTE]
> ARIA の `textbox` ロールの代わりに、`type="text"` を指定した {{HTMLElement("input")}} 要素または {{HTMLElement("textarea")}} 要素を使用することを推奨します。いずれかの意味を持つ要素を使用する場合、ARIA の `textbox` ロールは不要です。[HTML で ARIA を使用する場合の注意事項](https://w3c.github.io/using-aria/)を参照してください。

## ユーザーエージェントと支援技術への影響

要素に `textbox` ロールが追加された場合、またはそのような要素が表示された場合、ユーザーエージェントは次のことを行うべきです。

- オペレーティングシステムのアクセシビリティ API で、要素を `textbox` ロールを持つものとして公開します。
- オペレーティングシステムのアクセシビリティ API に対応している場合は、アクセシブルなテキストボックスイベントを発生させます。

支援技術製品はそのようなイベントを待ち受け、ユーザーに通知するべきです。

- スクリーンリーダーは、フォーカスが最初にテキストボックスに移動したとき、そのラベルとロールを読み上げるべきです。テキストボックスにコンテンツが含まれている場合は、通常のテキストボックスと同様に読み上げるべきです。
- スクリーン拡大鏡はテキストボックスを拡大できます。

> [!NOTE]
> 支援技術がこの手法をどのように扱うべきかについては、意見が異なる場合があります。上記の情報はそうした意見の一つであり、規範的ではありません。

## ベストプラクティス

このロールが適用される HTML 要素には、必ず `contenteditable="true"` 属性を追加してください。`aria-readonly` を `true` に設定した場合でも、同様に追加してください。読み取り専用でない場合はコンテンツを編集可能であることを伝えるためです。

## 例

### 例 1: 単一行入力の HTML コードにロールを追加

次のスニペットは、`textbox` ロールを HTML ソースコードに直接追加する方法を示しています。

```html
<div role="textbox" contenteditable="true"></div>
```

### 例 2: 複数行入力の HTML コードにロールを追加

次のスニペットは、`textbox` ロールを HTML ソースコードに直接追加する方法を示しています。

```html
<div role="textbox" contenteditable="true" aria-multiline="true"></div>
```

## 関連情報

- [ARIA: `search` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/search_role)

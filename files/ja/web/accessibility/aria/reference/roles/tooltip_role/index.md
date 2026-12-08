---
title: "ARIA: tooltip ロール"
short-title: tooltip
slug: Web/Accessibility/ARIA/Reference/Roles/tooltip_role
l10n:
  sourceCommit: 5af4f6e12c119ea0d809b35b3fa3266a0fbe4ef4
---

`tooltip` は、ポインターを重ねたりキーボードフォーカスを当てたりしたときに要素の説明を表示する、コンテキスト上のテキストバブルです。

## 解説

ツールチップは、所有要素がフォーカスを受けるかカーソルを重ねられると、その要素に関するコンテキスト情報を提供します。それ以外ではページ上に表示されません。ツールチップは短い遅延の後に自動的に表示され、ユーザーが明示的に要求するものではありません。ツールチップは任意のコンテンツに配置できますが、一般的にはツールやコントロールのヒントとして、簡潔なラベル（またはラベルなしで、これはアクセシブルではありません）のアイコンに追加コンテンツを提供します。

ツールチップは、一般的にマウスを重ねてから 1 秒から 5 秒程度の短い遅延の後、または所有要素がキーボードフォーカスを受け取った後に表示されます。ユーザーの要求なしに自動的に開くのと同様に、フォーカスが失われるかマウスカーソルが要素の外に移動すると自動的に閉じられます。マウスカーソルがツールチップ自身の上に移動している間は開いたままにし、ユーザーが <kbd>Escape</kbd> キーを押したときにも閉じるべきです。

ツールチップ自身はフォーカスを受け取らず、タブ移動順序にも含まれないため、リンク、入力、ボタンなどの対話的な要素を含めることはできません。

`tooltip` ロールは、詳細情報を示す "i" アイコン ⓘ には適切ではありません。ツールチップは所有要素に直接関連します。`role="tooltip"` は、アイコンやコントロールではなく、ヒント内容を含む要素に指定します。ⓘ にカーソルを重ねたりフォーカスを当てたりしたときにツールチップを表示するには、トリガーにアクセス可能な名前を付け、ツールチップを `aria-describedby` で参照します。トリガーがフォーカスを受けるとヒント内容が読み上げられます。詳細情報は ⓘ 自体ではなく関連するコントロールを説明するため、[詳細情報アイコンの例](#詳細情報アイコンの使用)のように、コントロールにも `aria-describedby` を設定してください。

ARIA の `tooltip` ロールは、通常のブラウザーのツールチップ動作を補完するものです。ネイティブブラウザーのツールチップの例として、一部のブラウザーは要素を長くマウスオーバーしたときに、要素の [`title` 属性](/ja/docs/Web/HTML/Reference/Global_attributes/title)を表示するものがあります。この機能はキーボードフォーカスやタッチ操作では有効化できないため、アクセシブルではありません。ツールチップやタイトルとして含めるほど重要な情報であれば、可視テキストに含めることを検討してください。

`tooltip` ロールを持つ要素は、ツールチップが表示される前または表示されたときに [`aria-describedby`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-describedby) を使用して参照する必要があります。`aria-describedby` 属性はツールチップではなく、所有要素に指定します。

ツールチップは所有要素の [`aria-haspopup`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-haspopup) プロパティに関するポップアップとはみなされません。そのため、冒頭の定義で「テキストバブル」と表現しています。

ツールチップは表示されたり消えたりしますが、その表示は自動的に行われ、ユーザーが意図的に制御するものではないため、[`aria-expanded`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-expanded) ロールは対応していません。

ツールチップのアクセシブル名は、コンテンツから取得できます。理論上は [`aria-label`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-label) または [`aria-labelledby`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-labelledby) から取得できますが、ほとんどの場合、ツールチップに ARIA プロパティを使用してアクセシブル名を提供することは推奨されません。

ツールチップは追加情報を提供し、一般的にツールチップ自体を直接操作する必要はありません。ツールチップは通常、主要な要素の `id` を指定した [`aria-describedby`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-describedby)を介して、説明対象のコンテンツに関連付けられます。そのため、ツールチップにアクセス可能な名前が明示的に設定されている場合、その名前はツールチップのコンテンツではなく主要な要素の説明として公開されます。スクリーンリーダーのユーザーがツールチップのコンテンツを発見できない場合があります。

### 関連する WAI-ARIA のロール、ステート、プロパティ

- ツールチップコンテナーとなる要素には `role="tooltip"` を設定します。
- ツールチップを発生させる要素は、[`aria-describedby`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-describedby)でツールチップ要素を参照します。

### キーボード操作

- <kbd>Escape</kbd>
  - : ツールチップを閉じます。

ツールチップはフォーカスを受けるか要素にカーソルを重ねると、追加操作なしに表示されるべきです。所有要素からフォーカスが失われるか、カーソルが所有要素とツールチップの外に移動すると、自動的に消えるべきです。ツールチップがフォーカスを受け取っていない間は、<kbd>Escape</kbd> キーでツールチップを閉じるべきです。

### 必要な JavaScript 機能

- ツールチップはキーボードフォーカスとフォーカス解除、およびマウスのマウスオーバーとマウスアウトイベントによって表示または非表示になります。

- ツールチップ自身はフォーカスを受け取りません。フォーカスは所有要素に残ります。

- ツールチップは <kbd>Escape</kbd> キーで非表示にできます。

- ツールチップはカーソルを重ねたときに開いたままになります。

- ツールチップは JavaScript と CSS セレクターでのみ非表示になります。JavaScript を使用できない場合はツールチップが表示されます。

## アクセシビリティの注意事項

ツールチップに含めるほど重要な情報なら、常に表示すべきではないでしょうか。

ツールチップは、技術的には所有要素の外にマウスカーソルが移動したとしても、カーソルを重ねている間は開いたままにしなければなりません。カーソルをトリガーの上に置き続けないとマウスオーバーで表示されるコンテンツを認識できない可能性があるため、[WCAG 1.4.13](/ja/docs/Web/Accessibility/Guides/Understanding_WCAG/Perceivable#guideline_1.4_make_it_easier_for_users_to_see_and_hear_content_including_separating_foreground_from_background)では、表示されたコンテンツは永続的であり、ユーザー操作なしに消えるべきではないとされています。

## ベストプラクティス

ツールチップを使用して重要な情報を隠す代わりに、明確で簡潔な、常に表示される説明を書くことを検討してください。十分な表示領域がある場合は、ツールチップやトグレットチップを使用せず、明確なラベルと十分な本文を提供してください。

## 例

### ツールチップの使用

```html
<label for="password">パスワード:</label>
<input aria-describedby="passwordrules" id="password" type="password" />
<div role="tooltip" id="passwordrules">
  <p>パスワードのルール:</p>
  <ul>
    <li>8 文字以上</li>
    <li>小文字、大文字、数字、特殊文字をそれぞれ 1 文字以上含めてください</li>
    <li>このウェブサイト専用のパスワード</li>
  </ul>
</div>
```

ツールチップは CSS を使用して実装できます。JavaScript を使用してクラス名を変更し、ユーザーが <kbd>Escape</kbd> キーを押したときにツールチップを非表示にするクラスにします。

```css
[role="tooltip"] {
  visibility: hidden;
  position: absolute;
  top: 2rem;
  left: 2rem;
  background: black;
  color: white;
  padding: 0.5rem;
  border-radius: 0.25rem;
  /* 入力からツールチップへカーソルを移動できるよう、
  非表示になるまで少し待つ */
  transition: visibility 0.5s;
}
[aria-describedby]:hover,
[aria-describedby]:focus {
  position: relative;
}
[aria-describedby]:hover + [role="tooltip"],
[aria-describedby]:focus + [role="tooltip"],
[role="tooltip"]:hover,
[role="tooltip"]:focus {
  visibility: visible;
}
```

{{EmbedLiveSample("ツールチップの使用", "", 300)}}

上記は、既定で CSS によりツールチップを非表示にし、ユーザーが <kbd>Escape</kbd> キーを押した場合に JavaScript が `hide-tooltip` クラスを追加すると高い詳細度でツールチップが確実に表示されないようにします。所有要素がフォーカスを受けると相対位置に配置され、ツールチップが表示されます。ツールチップの上にカーソルを重ねたときにもツールチップを表示したままにします。[WCAG 1.4.13](#アクセシビリティの注意事項)に合致します。ここでは、カーソルが入力からツールチップへ移動してもツールチップが消えないよう、0.5秒待つようにしています。ツールチップをカーソルで重ねても表示したままにする透明な要素で隙間を埋めるなど、他の方法もあります。

### 詳細情報アイコンの使用

この例では、ⓘ ボタンにカーソルを重ねるかキーボードフォーカスを当てるとツールチップを表示します。ボタンには{{glossary("accessibility_name", "アクセシブル名")}}があり、[`aria-describedby`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-describedby)でツールチップを参照しています。ボタンがフォーカスを受けるとツールチップの内容が読み上げられます。入力もツールチップで `aria-describedby` を参照しています。ツールチップが非表示の場合でも、情報がそのコントロールを説明するためです。

```html
<label for="username">ユーザー名:</label>
<input id="username" aria-describedby="username-help" />
<div class="info">
  <button
    type="button"
    aria-label="ユーザー名に関する詳細情報"
    aria-describedby="username-help">
    <span aria-hidden="true">ⓘ</span>
  </button>
  <div role="tooltip" id="username-help">
    <p>ユーザー名はコメントと一緒に公開されます。</p>
  </div>
</div>
```

ツールチップはアイコンの下に配置されます。テキストバブルの上部に余白を設けることでボタンとの間を埋め、ポインターをツールチップに移動してもツールチップが閉じないようにします。

```css
.info {
  display: inline-block;
  position: relative;
}

[role="tooltip"] {
  visibility: hidden;
  position: absolute;
  top: 100%;
  right: 0;
  width: 15rem;
  padding-top: 0.5rem;
  z-index: 1;
}

.info:hover [role="tooltip"],
.info:focus-within [role="tooltip"] {
  visibility: visible;
}

[role="tooltip"] p {
  margin: 0;
  padding: 0.75rem;
  border-radius: 0.25rem;
  background: #222222;
  color: white;
  box-shadow: 0 2px 6px #00000044;
}

[role="tooltip"]::before {
  content: "";
  position: absolute;
  top: 0;
  right: 0.5rem;
  border-right: 0.5rem solid transparent;
  border-bottom: 0.5rem solid #222222;
  border-left: 0.5rem solid transparent;
}
```

ボタンにフォーカスがある間、またはポインターがボタンまたはツールチップの上にある間、ツールチップは表示されます。どちらの条件にも当てはまらないときは非表示になります。

{{EmbedLiveSample("詳細情報アイコンの使用", "", 200)}}

## 仕様書

{{Specifications}}

## 関連情報

- [`dialog` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/dialog_role)
- [CSS: `:focus` 擬似クラス](/ja/docs/Web/CSS/Reference/Selectors/:focus)
- [Tooltips & Toggletips](https://inclusive-components.design/tooltips-toggletips/)（Heydon Pickering、英語）
- [WCAG 1.4.13 の理解: ホバーまたはフォーカス時のコンテンツ（レベル AA）](https://www.w3.org/WAI/WCAG21/Understanding/content-on-hover-or-focus.html)<sup>(英語)</sup>

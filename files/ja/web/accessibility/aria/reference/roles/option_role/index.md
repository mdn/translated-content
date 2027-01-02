---
title: "ARIA: option ロール"
short-title: option
slug: Web/Accessibility/ARIA/Reference/Roles/option_role
l10n:
  sourceCommit: 1474534461893381d54c502e655f334b5568e597
---

`option` ロールは `listbox` で選択可能な項目に使用します。

## 解説

`option` ロールは [`listbox`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/listbox_role) 内でユーザーが選択できるものを識別するために使用します。これらの選択肢は {{HTMLElement('select')}} 要素内の {{HTMLElement('option')}} 要素と似ていますが、画像を格納することができます。

選択可能な選択肢はすべて、[`aria-selected`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-selected) をその状態に一致させる必要があります（選択されているときは `true`、選択されていないときは `false`）。選択肢が選択できない場合は、`aria-selected` を省略できます。無効な選択肢は、[`aria-disabled="true"`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-disabled) と `aria-selected="false"` を設定して、選択肢は存在するものの無効であることをユーザーに伝えます。

`option` ロールは `listbox` の選択可能な選択肢を特定するためのものです。選択肢にはアクセシブル名を指定しなければなりません。一般的に、選択肢のアクセシブル名は要素の子孫コンテンツから決まります。

作成者は、`option` ロールを持つ要素に [`aria-label`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-label) または [`aria-labelledby`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-labelledby) を指定することで、アクセシブル名を明示的に提供することもできます。`aria-label` または `aria-labelledby` を使用し、選択肢が目に見えるテキストラベルも表示する場合、作成者は [WCAG 達成基準 2.5.3 ラベル名](https://www.w3.org/WAI/WCAG21/Understanding/label-in-name.html)<sup>(英語)</sup>を満たさなければなりません。

可能な限り、代わりに {{HTMLElement("select")}} 要素または `checkbox` 型または `radio` 型の {{HTMLElement("input")}} 要素を使用することを強く推奨します。これらのネイティブ HTML 要素は、すべての子孫要素のフォーカス管理を自動的に行うキーボード操作機能を提供します。

### すべての子孫は表示用になる

プラットフォームアクセシビリティ API で表現されるユーザーインターフェイスコンポーネントには、テキストしか含められないものがあります。アクセシビリティ API には、`option` 内に含まれる意味を持つ要素を表現する方法がありません。この制限に対応するため、ブラウザーは任意の `option` 要素のすべての子孫要素に [`presentation`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/presentation_role) ロールを自動的に適用します。これは、`presentation` ロールが意味を持つ子要素に対応しないためです。

例えば、見出しを格納した次の `option` 要素を考えてみましょう。

```html
<div role="option"><h3>選択肢のタイトル</h3></div>
```

`option` の子孫は表示用になるため、次のコードは同等です。

```html
<div role="option"><h3 role="presentation">選択肢のタイトル</h3></div>
```

支援技術のユーザーからは、前述のコードスニペットは[アクセシビリティツリー](/ja/docs/Glossary/Accessibility_tree)内では次のコードと同等なので、見出しは存在しません。

```html
<div role="option">選択肢のタイトル</div>
```

### 関連する ARIA のロール、ステート、プロパティ

#### 関連ロール

- [`listbox`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/listbox_role)
  - : 選択肢は `listbox` に格納されているか、または `listbox` が自分自身で所有している必要があります。

#### ステートとプロパティ

- [`aria-selected`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-selected)
  - : 選択肢の選択状態を記述するために使用します。省略可能です。

- [`aria-checked`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-checked)
  - : 複数選択する選択肢のチェック状態を記述するために使用します。`true`、`false`、`mixed` に対応します。省略可能です。

- [`aria-posinset`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-posinset)
  - : 仮想スクロールなど、選択肢の集合が DOM と一致しない場合、すなわち一度に一部の選択肢しか存在しない場合に、選択肢の位置を記述するために使用します。省略可能です。

- [`aria-setsize`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-setsize)
  - : `aria-posinset` と併用して選択肢の総数を示します。省略可能です。

- [`aria-disabled`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-disabled)
  - : 選択肢は存在しますが編集できないことを示します。省略可能です。

- [`aria-hidden`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-hidden)
  - : 選択肢を支援技術から隠すために使用します。冗長なコンテンツなど支援技術での操作性が向上する場合にのみ、表示されないコンテンツまたは表示されるコンテンツを隠すために使用してください。省略可能です。

- [`aria-invalid`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-invalid)
  - : アプリケーションによって選択肢の値が不正とみなされることを示すために使用します。省略可能です。

- [`aria-busy`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-busy)
  - : 読み込み中など、要素が変更されていることを示すために使用します。省略可能です。

- [`aria-labelledby`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-labelledby)
  - : 選択肢をラベル付けする要素を示すために使用します。適切な場合は、代わりに選択肢のコンテンツを使用してください。省略可能です。

- [`aria-label`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-label)
  - : 選択肢をラベル付けするために使用します。ラベルが DOM に存在する場合は、代わりに `aria-labelledby` を使用してください。省略可能です。

## 仕様書

{{Specifications}}

## 関連情報

- HTML {{HTMLElement('select')}} 要素
- HTML {{HTMLElement('label')}} 要素
- HTML {{HTMLElement('option')}} 要素
- [ARIA: `combobox` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/combobox_role)
- [ARIA: `list` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/list_role)
- [ARIA: `listbox` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/listbox_role)

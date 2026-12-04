---
title: "ARIA: checkbox ロール"
short-title: checkbox
slug: Web/Accessibility/ARIA/Reference/Roles/checkbox_role
l10n:
  sourceCommit: 5af4f6e12c119ea0d809b35b3fa3266a0fbe4ef4
---

`checkbox` ロールは、チェック可能な対話型コントロールのためのものです。`role="checkbox"` が指定された要素には、支援技術にチェックボックスのステートを通知するために、[`aria-checked`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-checked) 属性も指定する必要があります。

```html
<span
  role="checkbox"
  aria-checked="false"
  tabindex="0"
  aria-labelledby="chk1-label"></span>
<label id="chk1-label">設定を記憶する</label>
```

> [!NOTE]
> ARIA を使う際の第一のルールは、必要な意味と振る舞いを備えたネイティブの HTML 要素や属性を利用できるなら、それを使うことです。ARIA を追加するために要素を転用する代わりに、ネイティブの [HTML チェックボックス (`<input type="checkbox">`)](/ja/docs/Web/HTML/Reference/Elements/input/checkbox) を、関連付けた {{HTMLElement('label')}} と共に使用してください。ネイティブ要素は必要な機能をすべて備えています。

```html
<input type="checkbox" id="chk1-label" name="RememberPreferences" />
<label for="chk1-label">設定を記憶する</label>
```

## 解説

ネイティブの HTML チェックボックス ([`<input type="checkbox">`](/ja/docs/Web/HTML/Reference/Elements/input/checkbox)) は、`checked` と `not checked` の 2 つの状態のみを持ちます。不確定状態 ([`indeterminate`](/ja/docs/Web/HTML/Reference/Elements/input/checkbox#indeterminate_state_checkboxes)) は JavaScript で設定できます。一方、`role="checkbox"` を持つ要素は、`aria-checked` 属性を通じて `true`、`false`、`mixed` の 3 つの状態を公開できます。

チェックボックスは対話的なコントロールであるため、フォーカス可能でキーボードからアクセスできる必要があります。 ロールがフォーカス不可能な要素に適用される場合は、[`tabindex`](/ja/docs/Web/HTML/Reference/Global_attributes/tabindex) 属性を使用してこれを変更します。 チェックボックスをアクティブ化するために必要なキーボードショートカットは、<kbd>スペース</kbd> キーです。

開発者は、チェックボックスがアクティブ化されたときに、`aria-checked` 属性の値を動的に変更する必要があります。

### すべての子孫は表示用途になる

プラットフォームのアクセシビリティ API で表される際、テキストのみを含むことができるユーザーインターフェイス要素がいくつかあります。アクセシビリティ API は、`checkbox` に含まれる意味を持つ要素を表す方法を持っていません。
この制限に対処するため、ブラウザーは `checkbox` 要素のすべての子孫要素に [`presentation`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/presentation_role) ロールを自動的に適用します。このロールは、意味のある子要素に対応しないためです。

例えば、見出しを含む以下の `checkbox` 要素を考えてみましょう。

```html
<div role="checkbox"><h6>このチェックボックスの名前</h6></div>
```

`checkbox` の子要素はプレゼンテーション要素であるため、次のコードは以下と同等です。

```html-nolint
<div role="checkbox"><h6 role="presentation">このチェックボックスの名前</h6></div>
```

支援技術のユーザーの視点から見ると、この見出しは存在しません。なぜなら、前回のコードスニペットは、[アクセシビリティツリー](/ja/docs/Glossary/Accessibility_tree)において以下と同等だからです。

```html
<div role="checkbox">このチェックボックスの名前</div>
```

### 関連する WAI-ARIA のロール、ステート、プロパティ

- [`aria-checked`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-checked)
  - : `aria-checked` の値は、チェックボックスのステートを定義します。 この属性には、次の 3 つの値のいずれかがあります。
    - `true`
      - : チェックボックスがチェックされています
    - `false`
      - : チェックボックスがチェックされていません
    - `mixed`
      - : チェックボックスが部分的にチェックされているか、中立です

- `tabindex="0"`
  - : 支援技術のユーザーが Tab で移動してすぐに読み始めることができるように、フォーカス可能にするために使用します。

### キーボード操作

| キー                | 機能                                 |
| ------------------- | ------------------------------------ |
| <kbd>スペース</kbd> | チェックボックスをアクティブ化します |

### 必要な JavaScript

#### 必要なイベントハンドラー

- `onclick`
  - : チェックボックスと、その状態を変更する関連ラベルの両方に対するマウスクリックを処理し、`aria-checked` 属性の値を変更するとともに、視覚障碍のないユーザーにチェック状態が見えるよう、チェックボックスの外観を変更します。
- `onKeyDown`
  - : ユーザーが <kbd>スペース</kbd> キーを押した場合を処理して、`aria-checked` 属性の値を変更することでチェックボックスの状態を変更し、視覚障碍のないユーザーにもチェック状態が見えるよう、チェックボックスの外観を変更します。

## アクセシビリティの注意事項

要素に `checkbox` ロールが追加された場合、ユーザーエージェントは次のことを行います。

- オペレーティングシステムのアクセシビリティ API で、その要素を `checkbox` ロールを持つものとして公開します。
- `aria-checked` の値が変わったら、アクセシビリティ状態の変化を示すイベントを送信します。

支援技術には、次の動作が期待されます。

- スクリーンリーダーは要素をチェックボックスとして読み上げ、必要に応じてアクティブ化の方法を案内します。

チェックボックスの実装者は、次のことを行ってください。

- キーボード操作とクリックの両方で、チェックボックスに到達して操作できるようにします。
- ユーザー操作後も `aria-checked` 属性を最新の状態に保ちます。
- チェックボックスにフォーカスがあることを示すスタイルを指定します。

> [!NOTE]
> 支援技術がこの手法をどのように扱うべきかについては、意見が分かれることがあります。上記の情報はそのような意見の 1 つであり、変更される可能性があります。

## ベストプラクティス

ARIA を使う際の第一のルールは、必要な意味と振る舞いを備えたネイティブの HTML 要素や属性を利用できるなら、それを使うことです。要素を転用して ARIA ロール、ステート、プロパティを追加するのではなく、ネイティブ機能を使ってください。そのため、JavaScript と ARIA でチェックボックスの機能を再現するより、フォームコントロールである[ネイティブの HTML チェックボックス](/ja/docs/Web/HTML/Reference/Elements/input/checkbox)を使用することを推奨します。

## 例

次の例では、CSS と JavaScript を使用して、本来は意味を持たないチェックボックス要素を作成し、その要素のチェック状態（チェックあり／なし）を処理しています。

### HTML

```html
<span
  role="checkbox"
  id="chkPref"
  aria-checked="false"
  tabindex="0"
  aria-labelledby="chk1-label"></span>
<label id="chk1-label">設定を記憶する</label>
```

### CSS

```css
[role="checkbox"] {
  padding: 5px;
}

[role="checkbox"]:focus {
  border: 2px solid #0198e1;
}

[aria-checked="true"]::before {
  content: "[x]";
}

[aria-checked="false"]::before {
  content: "[ ]";
}
```

### JavaScript

```js
const item = document.getElementById("chkPref");
const label = document.getElementById("chk1-label");

function changeCheckbox(code) {
  const checked = item.getAttribute("aria-checked");

  if (code && code !== "Space") {
    return;
  }
  if (checked === "true") {
    item.setAttribute("aria-checked", "false");
  } else {
    item.setAttribute("aria-checked", "true");
  }
}

item.addEventListener("keydown", (event) => {
  changeCheckbox(event.code);
});

label.addEventListener("keydown", (event) => {
  changeCheckbox(event.code);
});

item.addEventListener("click", changeCheckbox);
label.addEventListener("click", changeCheckbox);
```

{{EmbedLiveSample("例", 230, 250)}}

## 関連情報

- [`<input type="checkbox">`](/ja/docs/Web/HTML/Reference/Elements/input/checkbox)
- [ARIA: `radio` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/radio_role)
- [ARIA: `menuitem` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/menuitem_role)
- [ARIA: `menuitemcheckbox` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/menuitemcheckbox_role)
- [ARIA: `menuitemradio` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/menuitemradio_role)
- [ARIA: `switch` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/switch_role)
- [ARIA: `option` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/option_role)

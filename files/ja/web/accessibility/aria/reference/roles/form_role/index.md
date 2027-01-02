---
title: "ARIA: form ロール"
short-title: form
slug: Web/Accessibility/ARIA/Reference/Roles/form_role
l10n:
  sourceCommit: 5af4f6e12c119ea0d809b35b3fa3266a0fbe4ef4
---

`form` ロールは、HTML のフォームと同等の機能を提供するページ上の要素のグループを識別するために使えます。フォームに[アクセス可能な名前](/ja/docs/Glossary/Accessible_name)がなければ、ランドマーク領域として公開されません。

```html
<div role="form" id="contact-info" aria-label="連絡先情報">
  <!-- フォームのコンテンツ -->
</div>
```

これは、ユーザーの連絡先情報を収集して保存するフォームです。

> [!WARNING]
> よほどの理由がない限り、ARIA の `form` ロールではなく、HTML の {{htmlelement("form")}} 要素でフォームコントロールを囲んでください。
> HTML の `<form>` 要素だけで、支援技術にフォームがあることを伝えられます。

## 解説

`form` [ランドマークロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles#3._ランドマークロール)は、他の名前付きランドマーク（例: [`main`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/main_role) や [`search`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/search_role)）が適切でない場合に、項目やオブジェクトの集合全体でフォームを構成するコンテンツ領域を識別します。

> [!NOTE]
> {{HTMLElement('form')}} 要素にアクセス可能な名前が付けられていれば、コンテンツのセクションが `form` ランドマークとして自動的に伝えられます。開発者は ARIA よりも、適切な意味付けを持つ HTML 要素を常に優先するべきです。

可能であれば HTML の {{HTMLElement('form')}} 要素を使ってください。アクセス可能な名前（[`aria-labelledby`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-labelledby)、[`aria-label`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-label)、[`title`](/ja/docs/Web/HTML/Reference/Global_attributes/title) など）が付けられている場合、`<form>` 要素は `form` ランドマークを定義します。ユーザーがフォームの目的を理解できるよう、文書内の各フォームには一意のラベルを付けてください。このラベルは支援技術のユーザーだけでなく、すべてのユーザーに見えるようにします。検索機能に使うフォームには、`form` ランドマークではなく `search` ランドマークを使ってください。

`role="form"` はページの領域を識別するために使い、個々のフォームフィールドを識別するためには使わないでください。`<form>` の代わりに `form` ランドマークを使う場合でも、{{HTMLElement('button')}}、{{HTMLElement('input')}}、{{HTMLElement('select')}}、{{HTMLElement('textarea')}} などのネイティブな HTML フォームコントロールを使うことをお勧めします。

### 関連する WAI-ARIA のロール、ステート、プロパティ

このロールに固有のステートやプロパティはありません。

### キーボード操作

このロールに固有のキーボード操作はありません。

### 必要な JavaScript 機能

- `onsubmit`
  - : `onSubmit` イベントハンドラーは、フォームの送信時に発生するイベントを処理します。`<form>` 以外の要素は送信できないため、JavaScript で代替のデータ送信方法を構築する必要があります。たとえば、{{domxref("Window/fetch", "fetch()")}} を使います。

## アクセシビリティに関する懸念

### 控えめに使用する

[ランドマークロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles#3._ランドマークロール)は、文書の大きなセクションを識別するためのものです。ランドマークロールを使いすぎると、スクリーンリーダーに「ノイズ」が生じ、ページ全体のレイアウトを理解しにくくなる場合があります。

### 入力はフォームではない

[フォーム要素](/ja/docs/Web/HTML/Reference/Elements#forms)（入力、テキスト領域、選択など）それぞれに `role="form"` を宣言する必要はありません。フォーム要素を囲む HTML 要素に宣言してください。理想的には、囲む要素に {{HTMLElement('form')}} 要素を使い、`role="form"` は宣言しないでください。

### 検索

フォームを検索に使う場合は、より専門的な [`role="search"`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/search_role) を使ってください。

## ベストプラクティス

### HTML を優先する

{{HTMLElement('form')}} 要素を使うと、その要素が `form` ロールを持つことが自動的に伝えられます。可能であれば、`form` ロールの代わりに意味的に適切な `<form>` 要素を使ってください。

### ランドマークのラベル付け

ARIA では必須ではありませんが、`form` ロールにはアクセス可能な名前を強く推奨します。

ランドマークとして公開する必要がある各 {{HTMLElement('form')}} 要素と `form` ロールには、アクセス可能な名前を付けてください。この名前により、支援技術のユーザーはフォームランドマークの目的をすばやく理解できます。

`role="form"` を設定した要素と同じ要素に `aria-labelledby`、`aria-label`、または `title` を設定し、アクセス可能な名前を付けてください。

#### `role="form"` の使用

```html
<div role="form" id="gift-cards" aria-label="ギフトカードの購入">
  <!-- フォームのコンテンツ -->
</div>
```

#### 冗長な説明

スクリーンリーダーはランドマークのロールを読み上げるため、ラベルでそのランドマークの種類を説明する必要はありません。たとえば、`role="form"` に `aria-label="お問い合わせフォーム"` を設定すると、「お問い合わせフォームフォーム」と重複して読み上げられる場合があります。

## 例

```html
<div role="form" id="send-comment" aria-label="コメントを追加">
  <label for="username">ユーザー名</label>
  <input
    id="username"
    name="username"
    autocomplete="nickname"
    autocorrect="off"
    type="text" />

  <label for="email">メールアドレス</label>
  <input
    id="email"
    name="email"
    autocomplete="email"
    autocapitalize="off"
    autocorrect="off"
    spellcheck="false"
    type="text" />

  <label for="comment">コメント</label>
  <textarea id="comment" name="comment"></textarea>

  <input value="コメント" type="submit" />
</div>
```

代わりに `<form>` を使うことをお勧めします。

```html
<form id="send-comment" aria-label="コメントを追加">…</form>
```

## 仕様書

{{Specifications}}

## 関連情報

- {{HTMLElement('form')}} 要素
- {{HTMLElement('legend')}} 要素

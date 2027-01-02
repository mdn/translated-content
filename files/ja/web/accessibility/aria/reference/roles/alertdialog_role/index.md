---
title: "ARIA: alertdialog ロール"
short-title: alertdialog
slug: Web/Accessibility/ARIA/Reference/Roles/alertdialog_role
l10n:
  sourceCommit: 705109e85b6c5a9142260c58a617ef295b3b1316
---

**`alertdialog`** ロールは、重要なメッセージを伝えて応答を要求するために、ユーザーのワークフローを中断するモーダルのアラートダイアログに使用します。

## 解説

`alertdialog` ロールは、ユーザーの即時の注意を必要とする緊急の情報を通知するために使用します。ダイアログを含む要素に `role="alertdialog"` を指定すると、支援技術は内容をページ内のほかのコンテンツと区別し、グループ化されていると識別できます。例として、確認を必要とするエラーメッセージや、操作の確認を促すダイアログがあります。

名前が示す通り、`alertdialog` は [`dialog`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/dialog_role) ロールと [`alert`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/alert_role) ロールの組み合わせです。`alertdialog` は、`alert` と似た用途を持つ一種の `dialog` ですが、ユーザーの応答が必要な場合に使用します。

> [!NOTE]
> `alertdialog` ロールは、関連付けられたインタラクティブなコントロールを持つアラートメッセージにのみ使用してください。アラートダイアログに静的コンテンツしかなく、インタラクティブなコントロールがまったくない場合は、代わりに [`alert`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/alert_role) を使用してください。

ダイアログの一種であるため、[`dialog`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/dialog_role) ロールのステート、プロパティ、キーボードフォーカス要件は、`alertdialog` ロールにも適用されます。

緊急性が高くユーザーのワークフローを中断するため、アラートダイアログは[モーダル](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-modal)である必要があります。

アラートダイアログには、確認、閉じる、キャンセルなど、少なくとも 1 つのフォーカス可能なコントロールが必要です。アラートダイアログが表示されたら、そのコントロールへフォーカスを移動しなければなりません。アラートダイアログには、テキストフィールドやチェックボックスなどの追加のインタラクティブなコントロールを含めることができます。

`alertdialog` ロールは、確認を必要としない `alert` ダイアログ ([`Window.alert()`](/ja/docs/Web/API/Window/alert)) やプロンプト ([`Window.prompt()`](/ja/docs/Web/API/Window/prompt)) を含む、ほかのダイアログの代替として使用しないでください。

`role="alertdialog"` を指定するだけでは、アラートダイアログをアクセシブルにするには不十分です。次の点も重要です。

- アラートダイアログにラベルを付けることを強く推奨します
- キーボードフォーカスを正しく管理しなければなりません

`alertdialog` ロールのアクセシブル名は ARIA では必須ではありませんが、強く推奨します。[`aria-labelledby`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-labelledby) または [`aria-label`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-label) を使用してアクセシブル名を定義してください。アラートダイアログのテキストには、[`aria-describedby`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-describedby) を使用した{{glossary("accessible description")}}が必要です。

### 関連する WAI-ARIA のロール、ステート、プロパティ

- [`aria-labelledby`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-labelledby)
  - : この属性を使用してアラートダイアログにラベルを付けます。一般に、`aria-labelledby` 属性の値は、アラートダイアログのタイトルに使用する要素の IDです。

- [`aria-describedby`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-describedby)
  - : この属性を使用して、アラートダイアログのコンテンツの説明を指定します。一般に、`aria-describedby` 属性の値は、アラートダイアログのメッセージを含む要素の ID で、通常はタイトルの直後に現れます。

## 例

### 例 1: 基本的なアラートダイアログ

```html
<div
  role="alertdialog"
  aria-labelledby="dialog1Title"
  aria-describedby="dialog1Desc">
  <div role="document" tabindex="0">
    <h2 id="dialog1Title">ログインセッションの有効期限が間近です</h2>
    <p id="dialog1Desc">
      セッションを延長するには、OK ボタンをクリックしてください
    </p>
    <button>OK</button>
  </div>
</div>
```

上記のコードスニペットは、メッセージと OK ボタンだけを提供するアラートダイアログのマークアップ方法を示しています。

### 例 2: 2 つの選択肢を持つ確認ダイアログ

```html
<div
  id="alert_dialog"
  role="alertdialog"
  aria-modal="true"
  aria-labelledby="dialog_label"
  aria-describedby="dialog_desc">
  <h2 id="dialog_label">確認</h2>
  <div id="dialog_desc">
    <p>この画像を削除してもよろしいですか？</p>
    <p>この変更は取り消せません。</p>
  </div>
  <ul>
    <li>
      <button id="close-btn" type="button">いいえ</button>
    </li>
    <li>
      <button id="confirm-btn" type="button" aria-controls="form">はい</button>
    </li>
  </ul>
</div>
```

```js
document.getElementById("close-btn").addEventListener("click", () => {
  closeDialog();
});
document.getElementById("confirm-btn").addEventListener("click", (event) => {
  deleteFile();
});
```

## 仕様書

{{Specifications}}

## 関連情報

- HTML の {{HTMLElement("dialog")}} 要素
- [`dialog` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/dialog_role)
- [`alert` ロール](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/alert_role)
- [`aria-modal` 属性](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-modal)
- [`Window.alert()`](/ja/docs/Web/API/Window/alert)
- [`Window.prompt()`](/ja/docs/Web/API/Window/prompt)

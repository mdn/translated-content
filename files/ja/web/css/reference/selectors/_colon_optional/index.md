---
title: "`:optional` 擬似クラス"
short-title: :optional
slug: Web/CSS/Reference/Selectors/:optional
l10n:
  sourceCommit: bf3b0f3217d5d5a6957e9e17f863ece19d939d20
---

**`:optional`** は [CSS](/ja/docs/Web/CSS) の[擬似クラス](/ja/docs/Web/CSS/Reference/Selectors/Pseudo-classes)で、{{HTMLElement("input")}}, {{HTMLElement("select")}}, {{HTMLElement("textarea")}} 要素のうち [`required`](/ja/docs/Web/HTML/Reference/Elements/input#required) 属性が設定されていないものすべてを表します。

{{InteractiveExample("CSS デモ: :optional", "tabbed-standard")}}

```css interactive-example
label {
  display: block;
  margin-top: 0.5em;
}

fieldset {
  margin-top: 0.5em;
}

*:optional {
  background-color: palegreen;
}
```

```html interactive-example
<label for="name">名前（必須）:</label>
<input id="name" name="name" type="text" required />

<label for="birth">生年月日:</label>
<input id="birth" name="birth" type="date" />

<label for="origin">どのようにして当サイトを知りましたか？（必須）</label>
<select id="origin" name="origin" required>
  <option value="">選択してください</option>
  <option value="google">Google</option>
  <option value="facebook">Facebook</option>
  <option value="advertisement">広告</option>
</select>

<fieldset>
  <legend>希望する連絡方法:</legend>
  <label>
    <input name="contact" type="radio" value="email" checked /> メール
  </label>
  <label><input name="contact" type="radio" value="phone" /> 電話</label>
</fieldset>

<label>
  <input name="newsletter" type="checkbox" checked />
  パーソナライズされたニュースレターを購読します。
</label>
<label>
  <input name="privacy" type="checkbox" required />
  プライバシーポリシーを読み、同意します（必須）。
</label>
```

この擬似クラスは、フォームを送信するにあたって必須ではない入力欄にスタイルを適用するのに便利です。

> [!NOTE]
> {{cssxref(":required")}} 擬似クラスは必須のフォーム欄を選択します。

## 構文

```css
:optional {
  /* ... */
}
```

## アクセシビリティ

[フォーム](/ja/docs/Web/HTML/Reference/Elements/form)に必須ではない {{htmlelement("input")}} が含まれている場合、必須の入力欄には [`required`](/ja/docs/Web/HTML/Reference/Elements/input#required) 属性を適用してください。これによって、読み上げソフトなどの支援技術を使用している人が、フォームを送信するためにどの入力欄が有効なコンテンツを必要とするかを理解することができます。

必須の入力欄を視覚的に示すのに、色だけに依存しないようにしてください。通常、説明する文字列やアイコンが使用されます。

- [MDN WCAG を理解する ― ガイドライン 3.3 の解説](/ja/docs/Web/Accessibility/Guides/Understanding_WCAG/Understandable#ガイドライン_3.3_—_入力支援_ユーザーが間違いを避けて修正できるようにする)
- [Understanding Success Criterion 3.3.2 | W3C Understanding WCAG 2.0](https://www.w3.org/TR/UNDERSTANDING-WCAG20/minimize-error-cues.html)<sup>(英語)</sup>

## 例

### 省略可能なフィールドの枠を紫にする

#### HTML

```html
<form>
  <div class="field">
    <label for="url_input">URL を入力:</label>
    <input type="url" id="url_input" />
  </div>

  <div class="field">
    <label for="email_input">メールアドレスを入力:</label>
    <input type="email" id="email_input" required />
  </div>
</form>
```

#### CSS

```css
label {
  display: block;
  margin: 1px;
  padding: 1px;
}

.field {
  margin: 1px;
  padding: 1px;
}

input:optional {
  border-color: rebeccapurple;
  border-width: 3px;
}
```

#### 結果

{{EmbedLiveSample('Examples', 600, 120)}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- 他の検証関連の擬似クラス: {{ cssxref(":required") }}, {{ cssxref(":invalid") }}, {{ cssxref(":valid") }}
- [フォームデータの検証](/ja/docs/Learn_web_development/Extensions/Forms/Form_validation)

---
title: "`:user-invalid` 擬似クラス"
short-title: :user-invalid
slug: Web/CSS/Reference/Selectors/:user-invalid
l10n:
  sourceCommit: bf3b0f3217d5d5a6957e9e17f863ece19d939d20
---

**`:user-invalid`** は [CSS](/ja/docs/Web/CSS) の[擬似クラス](/ja/docs/Web/CSS/Reference/Selectors/Pseudo-classes)で、ユーザーが操作した後、[制約検証](/ja/docs/Web/HTML/Guides/Constraint_validation)に基づき有効と判断されなかった検証済みのフォーム要素を表します。

ユーザーがフォームの送信を試みてから、そのフォーム要素を再び操作するまでの間、`:user-invalid` は {{CSSxRef(":invalid")}} または {{CSSxRef(":out-of-range")}} に該当する要素、または空欄で {{CSSxRef(":required")}} に該当する要素に一致します。

## 構文

```css
:user-invalid {
  /* ... */
}
```

## 例

### :user-invalid で色と記号を設定する

次の例では、ユーザーが入力欄を操作した後にのみ赤い境界線と ❌ が表示されます。
メールアドレス以外の値を入力して、動作を確認してみてください。

```html
<label for="email">メールアドレス（必須）:</label>
<input id="email" name="email" type="email" required />
<span></span>
```

```css
input:user-invalid {
  border: 2px solid red;
}

input:user-invalid + span::before {
  content: "✖";
  color: red;
}
```

{{EmbedLiveSample("Setting_a_color_and_symbol_on_user-invalid", 140, 100)}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{CSSxRef(":valid")}}
- {{CSSxRef(":invalid")}}
- {{CSSxRef(":required")}}
- {{CSSxRef(":optional")}}
- {{CSSxRef(":user-valid")}}

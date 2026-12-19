---
title: "`:focus-within` 擬似クラス"
short-title: :focus-within
slug: Web/CSS/Reference/Selectors/:focus-within
l10n:
  sourceCommit: bf3b0f3217d5d5a6957e9e17f863ece19d939d20
---

**`:focus-within`** は [CSS](/ja/docs/Web/CSS) の[擬似クラス](/ja/docs/Web/CSS/Reference/Selectors/Pseudo-classes)で、その要素または子孫要素にフォーカスがある場合に一致します。言い換えれば、それ自身が {{CSSxRef(":focus")}} 擬似クラスに該当するか、子孫に `:focus` に該当する要素がある要素を表します。（これは[シャドウツリー](/ja/docs/Web/API/Web_components/Using_shadow_DOM)における子孫も含みます。）

このセレクターは、よくある例のように、 {{HTMLElement("input")}} 欄の一つにユーザーがフォーカスを置いたときに、それを含む {{HTMLElement("form")}} 全体を強調する場合に便利です。

{{InteractiveExample("CSS デモ: :focus-within", "tabbed-shorter")}}

```css interactive-example
label {
  display: block;
  margin-top: 1em;
}

label:focus-within {
  font-weight: bold;
}
```

```html interactive-example
<p>どの風味をご注文されますか？</p>
<label>氏名: <input name="firstName" type="text" /></label>
<label
  >風味:
  <select name="flavor">
    <option>さくらんぼ</option>
    <option>緑茶</option>
    <option>ムーストラック</option>
    <option>ミントチップ</option>
  </select>
</label>
```

## 構文

```css
:focus-within {
  /* ... */
}
```

## 例

この例では、どちらかのテキスト入力欄にフォーカスがあると、コンテナーに特別な色のスタイルが適用されます。

### HTML

```html
<ul class="group">
  <li>
    <label for="given-name">名:</label>
    <input id="given-name" type="text" />
  </li>
  <li>
    <label for="family-name">姓:</label>
    <input id="family-name" type="text" />
  </li>
</ul>
```

### CSS

```css
.group {
  list-style: none;
  border: 1px solid;
  color: gray;
  padding: 4px;
}

.group:focus-within {
  background: #ffff88;
  color: black;
}

input {
  margin: 4px;
}
```

### 結果

{{EmbedLiveSample("Examples", 500, 150)}}

テキスト欄に入力してみてください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{CSSxRef(":focus")}}
- {{CSSxRef(":focus-visible")}}
- [Grab your user's attention with the focus-within selector](https://dev.to/vtrpldn/grab-your-user-s-attention-with-the-focus-within-css-selector-4d4)

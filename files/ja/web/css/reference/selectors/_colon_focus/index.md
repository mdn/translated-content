---
title: "`:focus` 擬似クラス"
short-title: :focus
slug: Web/CSS/Reference/Selectors/:focus
l10n:
  sourceCommit: bf3b0f3217d5d5a6957e9e17f863ece19d939d20
---

**`:focus`** は [CSS](/ja/docs/Web/CSS) の[擬似クラス](/ja/docs/Web/CSS/Reference/Selectors/Pseudo-classes)で、フォーカスを受け取った要素（フォームの入力欄など）を表します。通常、ユーザーが要素をクリックまたはタップしたときや、キーボードの <kbd>Tab</kbd> キーで選択したときに適用されます。

{{InteractiveExample("CSS デモ: :focus", "tabbed-shorter")}}

```css interactive-example
label {
  display: block;
  margin-top: 1em;
}

input:focus {
  background-color: lightblue;
}

select:focus {
  background-color: ivory;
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

> [!NOTE]
> この擬似クラスはフォーカスを持つ要素に対してのみ適用されます。フォーカスを持つ要素を*含む*要素を選択したい場合は、{{CSSxRef(":focus-within")}} を使用してください。

## 構文

```css
:focus {
  /* ... */
}
```

## アクセシビリティ

視覚的なフォーカスインジケーターが、弱視の人にも見えるようにしてください。これは、明るい場所（太陽の下の屋外など）で画面を見る人にも役立ちます。[WCAG 2.1 SC 1.4.11 Non-Text Contrast](https://www.w3.org/WAI/WCAG21/Understanding/non-text-contrast.html)<sup>(英語)</sup> は、視覚的なフォーカスインジケーターのコントラスト比を少なくとも 3:1 にすることを求めています。

- アクセシブルな視覚フォーカスインジケーター: [Give Your Site Some Focus! Tips for Designing Useful and Usable Focus Indicators](https://www.deque.com/blog/give-site-focus-tips-designing-usable-focus-indicators/)<sup>(英語)</sup>

### `:focus { outline: none; }`

[WCAG 2.1 SC 1.4.11 Non-Text Contrast](https://www.w3.org/WAI/WCAG21/Understanding/non-text-contrast.html)<sup>(英語)</sup> のコントラスト要件を満たす別のフォーカスの輪郭線に置き換えずに、フォーカスの輪郭線（視覚的なフォーカスインジケーター）を削除しないでください。

- ちょっとしたヒント: [Never remove CSS outlines](https://www.a11yproject.com/posts/never-remove-css-outlines/)<sup>(英語)</sup>

## 例

### HTML

```html
<div><input class="red-input" value="フォーカスで赤くなります。" /></div>
<div><input class="blue-input" value="フォーカスで青くなります。" /></div>
```

### CSS

```css
.red-input:focus {
  background: yellow;
  color: red;
}

.blue-input:focus {
  background: yellow;
  color: blue;
}
```

### 結果

{{EmbedLiveSample("Examples")}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{CSSxRef(":focus-visible")}}
- {{CSSxRef(":focus-within")}}

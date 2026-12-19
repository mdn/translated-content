---
title: "`:in-range` 擬似クラス"
short-title: :in-range
slug: Web/CSS/Reference/Selectors/:in-range
l10n:
  sourceCommit: bf3b0f3217d5d5a6957e9e17f863ece19d939d20
---

**`:in-range`** は [CSS](/ja/docs/Web/CSS) の[擬似クラス](/ja/docs/Web/CSS/Reference/Selectors/Pseudo-classes)で、現在の値が [`min`](/ja/docs/Web/HTML/Reference/Elements/input#min) および [`max`](/ja/docs/Web/HTML/Reference/Elements/input#max) 属性による制限範囲内にある {{htmlelement("input")}} 要素を表します。

{{InteractiveExample("CSS デモ: :in-range", "tabbed-shorter")}}

```css interactive-example
label {
  display: block;
  margin-top: 1em;
}

input:in-range {
  background-color: palegreen;
}
```

```html interactive-example
<label for="amount">チケットの枚数は？（2～6 枚）</label>
<input id="amount" name="amount" type="number" min="2" max="6" value="4" />

<label for="dep">出発日: （2022 年はすべて利用可能）</label>
<input
  id="dep"
  name="dep"
  type="date"
  min="2022-01-01"
  max="2022-12-31"
  value="2025-05-05" />

<label for="ret">帰還日: （2022 年はすべて利用可能）</label>
<input id="ret" name="ret" type="date" min="2022-01-01" max="2022-12-31" />
```

この擬似クラスは、入力欄の現在の値が許可された範囲内にあることをユーザーに視覚的に示すのに便利です。

> [!NOTE]
> この擬似クラスは範囲制限を持つ（または設定できる）要素にのみ適用されます。そのような制限がない場合は、要素は "in-range" にも "out-of-range" にもなりません。

## 構文

```css
:in-range {
  /* ... */
}
```

## 例

### HTML

```html
<p>
  <label for="value1">足の指の数は？有効な値は 1～10 です。</label>
  <input
    id="value1"
    name="value1"
    type="number"
    placeholder="1～10"
    min="1"
    max="10"
    value="12"
    required />
  <span></span>
</p>
```

### CSS

```css
input {
  border: 1px solid black;
}

input:in-range {
  background-color: rgb(0 255 0 / 25%);
}

input:out-of-range {
  background-color: rgb(255 0 0 / 25%);
  border: 2px solid red;
}

input:in-range + span::after {
  content: "値は有効です。";
}

input:out-of-range + span::after {
  content: "値が範囲外です！";
}
```

### 結果

{{EmbedLiveSample('Examples', 600, 140)}}

> [!NOTE]
> 空の `<input>` は範囲外としてカウントされず、 `:out-of-range` 擬似クラスセレクターで選択されることはありません。空の入力を選択するための {{cssxref(":blank")}} 擬似クラスがありますが、この記事を書いている時点では、実験的で対応が十分ではありません。また、 `required` 属性と {{cssxref(":invalid")}} 擬似クラスを使用すると、入力を必須にするためのより一般的なロジックとスタイルを提供できます (`:invalid` は空白および範囲外の入力のスタイルを指定します)。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{cssxref(":out-of-range")}}
- [フォームデータの検証](/ja/docs/Learn_web_development/Extensions/Forms/Form_validation)

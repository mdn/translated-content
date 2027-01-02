---
title: "`:placeholder-shown` 擬似クラス"
short-title: :placeholder-shown
slug: Web/CSS/Reference/Selectors/:placeholder-shown
l10n:
  sourceCommit: bf3b0f3217d5d5a6957e9e17f863ece19d939d20
---

**`:placeholder-shown`** は [CSS](/ja/docs/Web/CSS) の[擬似クラス](/ja/docs/Web/CSS/Reference/Selectors/Pseudo-classes)で、{{HTMLElement("input")}} または {{HTMLElement("textarea")}} 要素のうち、現在[プレイスホルダー文字列](/ja/docs/Web/HTML/Reference/Elements/input#placeholder)が表示されているものを表します。

{{InteractiveExample("CSS デモ: :placeholder-shown", "tabbed-shorter")}}

```css interactive-example
label {
  display: block;
  margin-top: 1em;
}

input:placeholder-shown {
  background-color: ivory;
  border: 2px solid darkorange;
  border-radius: 5px;
}
```

```html interactive-example
<label for="name">氏名:</label>
<input id="name" name="name" type="text" />

<label for="email">メールアドレス:</label>
<input id="email" name="email" type="email" placeholder="name@example.com" />

<label for="age">年齢:</label>
<input id="age" name="age" type="number" value="18" placeholder="18 歳以上" />
```

## 構文

```css
:placeholder-shown {
  /* ... */
}
```

## 例

### 基本的な例

この例は、プレイスホルダーが表示されているときに特殊なフォントと境界線を適用します。

#### HTML

```html
<input placeholder="何か入力してください！" />
```

#### CSS

```css
input {
  border: 1px solid black;
  padding: 3px;
}

input:placeholder-shown {
  border-color: teal;
  color: purple;
  font-style: italic;
}
```

#### 結果

{{EmbedLiveSample("Basic_example", 200, 80)}}

### 文字列があふれる場合

フォーム欄が小さすぎると、プレイスホルダーの文字列が望ましくない形で切り取られることがあります。{{cssxref("text-overflow")}} プロパティを使用すると、はみ出したテキストの表示方法を変更できます。

#### HTML

```html
<input id="input1" placeholder="氏名、ランク、シリアル番号" /> <br /><br />
<input id="input2" placeholder="氏名、ランク、シリアル番号" />
```

#### CSS

```css
#input2:placeholder-shown {
  text-overflow: ellipsis;
}
```

#### 結果

{{EmbedLiveSample("Overflowing_text", 200, 80)}}

### カスタマイズした入力欄

次の例では、生徒 ID 欄をカスタムスタイルで強調します。

#### HTML

```html
<p>
  <label for="name">生徒名:</label>
  <input id="name" placeholder="生徒名" />
</p>
<p>
  <label for="branch">生徒の所属:</label>
  <input id="branch" placeholder="所属名" />
</p>
<p>
  <label for="sid">8 桁の生徒 ID:</label>
  <input
    pattern="[0-9]{8}"
    id="sid"
    class="student-id"
    placeholder="8 桁の ID" />
</p>
```

#### CSS

```css
input {
  background-color: #e8e8e8;
  color: black;
}

input.student-id:placeholder-shown {
  background-color: yellow;
  color: red;
  font-style: italic;
}
```

#### 結果

{{EmbedLiveSample("Customized_input_field", 200, 180)}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{CSSxRef("::placeholder")}} 擬似要素はプレイスホルダー自身にスタイルを適用します。
- 関連する HTML 要素: {{HTMLElement("input")}}, {{HTMLElement("textarea")}}
- [HTML フォーム](/ja/docs/Learn_web_development/Extensions/Forms)

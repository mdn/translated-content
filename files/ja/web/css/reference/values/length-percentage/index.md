---
title: "`<length-percentage>` データ型"
short-title: <length-percentage>
slug: Web/CSS/Reference/Values/length-percentage
l10n:
  sourceCommit: c88e03530319b73272fd4f9a9f6ebe878f026004
---

**`<length-percentage>`** は [CSS](/ja/docs/Web/CSS) の[データ型](/ja/docs/Web/CSS/Reference/Values/Data_types)で、{{Cssxref("length")}} または {{Cssxref("percentage")}} のいずれかを表します。

## 構文

この型で使用できる個々の構文の詳細は、{{Cssxref("length")}} および {{Cssxref("percentage")}} の文書を参照してください。

## 形式文法

{{csssyntax}}

## 例

### length-percentage の例

この例では、`<length-percentage>` の値を使用するいくつかのプロパティを示しています。

#### HTML

```html
<p>パーセント値や長さは様々な場面で使うことができます。</p>
```

#### CSS

```css
p {
  /* length-percentage の例 */
  width: 75%;
  height: 200px;
  margin: 3rem;
  padding: 1%;
  border-radius: 10px 10%;
  font-size: 250%;
  line-height: 1.5em;

  /* length の例 */
  text-shadow: 1px 1px 1px red;
  border: 5px solid red;
  letter-spacing: 3px;

  /* パーセント値の例 */
  text-size-adjust: 20%;
}
```

#### 結果

{{EmbedLiveSample('length-percentage_examples', '100%', 320)}}

### calc() での使用

許容される型として `<length-percentage>` が指定されている場合、パーセント値は長さに解決されるため、{{cssxref("calc()")}} 式で使用できます。したがって、次の値はいずれも {{cssxref("width")}} で使用できます。

```css example-good
width: 200px;
width: 20%;
width: calc(100% - 200px);
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{cssxref("&lt;percentage&gt;")}}
- {{cssxref("&lt;length&gt;")}}
- [CSS 値と単位](/ja/docs/Web/CSS/Guides/Values_and_units)モジュール

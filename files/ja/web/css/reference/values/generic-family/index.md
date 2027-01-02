---
title: "`<generic-family>` データ型"
short-title: <generic-family>
slug: Web/CSS/Reference/Values/generic-family
l10n:
  sourceCommit: c88e03530319b73272fd4f9a9f6ebe878f026004
---

**`<generic-family>`** は [CSS](/ja/docs/Web/CSS) の[データ型](/ja/docs/Web/CSS/Reference/Values/Data_types)で、{{cssxref("font")}} 一括指定プロパティと {{cssxref("font-family")}} 個別指定プロパティで使用する、一般的なフォントファミリーのキーワード値を表します。 `<generic-family>` は、そのカテゴリーに属する 1 つ以上のローカルにインストールされたフォントを表します。

## 構文

### 値

`<generic-family>` は{{glossary("enumerated", "列挙")}}型で、次の値のいずれかを使用して指定します。

- `serif`
  - : セリフとは、文字の大きなストロークの端に付けられた小さな線またはストロークです。セリフフォントでは、グリフの線端が広がっていたり、先細りになっていたりします。例として、Lucida Bright、Lucida Fax、Palatino、Palatino Linotype、Palladio、URW Palladio などがあります。

- `sans-serif`
  - : セリフのないフォントです。グリフの線端は平坦で、装飾がありません。例として、Open Sans、Fira Sans、Lucida Sans、Lucida Sans Unicode、Trebuchet MS、Liberation Sans、Nimbus Sans L などがあります。

- `monospace`
  - : すべてのグリフの幅が同じ固定幅です。例として、Fira Mono、DejaVu Sans Mono、Menlo、Consolas、Liberation Mono、Monaco、Lucida Console などがあります。

- `cursive`
  - : 筆記体フォントのグリフは一般に、筆記体やその他の手書きの書体を使い、印刷された組版よりもペンや筆で手書きした文字に近い見た目になります。CSS では、筆画がつながっていないものも含め、あらゆる文字体系に対して `cursive` という用語を使用します。例として、Brush Script MT、Brush Script Std、Lucida Calligraphy、Lucida Handwriting、Apple Chancery などがあります。

- `fantasy`
  - : ファンタジーフォントは、主に文字の遊び心のある表現を含む装飾的なフォントです。ファンタジーフォントの例には、Papyrus、Herculanum、Party LET、Curlz MT、Harrington、Comic Sans MS などがあります。

- `system-ui`
  - : グリフは、指定されたプラットフォームのデフォルトのユーザーインターフェイスフォントから採られます。タイポグラフィの伝統は世界中で大きく異なるため、この一般的なファミリーは、他のファミリーにうまく分類できない書体のために提供されています。
    > [!NOTE]
    > その名の通り、`system-ui` は UI 要素をネイティブアプリのように見せるためのものであり、長い段落を組版するためのものではありません。そのため、表示される書体が一部のユーザーにとって好ましくない場合があります。例えば、Windows のデフォルトの CJK フォントはラテン文字の表示が不十分な場合があり、`lang` 属性が表示フォントに影響しないことがあります。OS によっては `system-ui` をカスタマイズできませんが、ブラウザーでは一般に `sans-serif` フォントファミリーをカスタマイズできます。長い段落には、代わりに `sans-serif` やその他の UI 以外のフォントファミリーを使用してください。

- `ui-serif`
  - : ユーザーインターフェイスのデフォルトのセリフフォントです。上記の `serif` の定義を参照してください。

- `ui-sans-serif`
  - : ユーザーインターフェイスのデフォルトのサンセリフフォントです。上記の `sans-serif` の定義を参照してください。

- `ui-monospace`
  - : ユーザーインターフェイスのデフォルトの等幅フォントです。上記の `monospace` の定義を参照してください。

- `ui-rounded`
  - : 丸みを帯びた特徴を持つ、ユーザーインターフェイスのデフォルトフォントです。

- `math`
  - : 数式を表示するためのフォントです。例えば、上付き文字や下付き文字、複数行にまたがる括弧、入れ子になった式、明確に異なる意味を持つ黒板太字のグリフなどに使用します。

- `fangsong`
  - : セリフ体の宋体と筆記体の楷体の中間に位置する、特定の漢字の書体です。政府文書でよく使用されます。

## 形式文法

{{CSSSyntaxRaw(`<generic-family> = serif | sans-serif | monospace | cursive | fantasy | system-ui | ui-serif | ui-sans-serif | ui-monospace | ui-rounded | math | fangsong`)}}

## 例

この例では、{{cssxref("font-family")}} プロパティで使用する、`<generic-family>` の列挙型の値をいくつか示します。

### HTML

```html
<ul>
  <li class="serif">serif</li>
  <li class="sans-serif">sans-serif</li>
  <li class="monospace">monospace</li>
  <li class="cursive">cursive</li>
  <li class="fantasy">fantasy</li>
  <li class="system-ui">system-ui</li>
</ul>
```

### CSS

```css
ul {
  font-size: 1.5rem;
  line-height: 2;
}
.serif {
  font-family: serif;
}
.sans-serif {
  font-family: sans-serif;
}
.monospace {
  font-family: monospace;
}
.cursive {
  font-family: cursive;
}
.fantasy {
  font-family: fantasy;
}
.system-ui {
  font-family: system-ui;
}
```

### 結果

{{EmbedLiveSample("Examples", "500", "355")}}

## 仕様書

{{Specifications}}

## 関連情報

- このデータ型を使用するプロパティ: {{cssxref("font-family")}} と {{cssxref("font")}}
- [CSS フォントモジュール](/ja/docs/Web/CSS/Guides/Fonts)

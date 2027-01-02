---
title: "`wrap-inside` プロパティ"
short-title: wrap-inside
slug: Web/CSS/Reference/Properties/wrap-inside
l10n:
  sourceCommit: dbd34c7e56c48d4b23dc1fe27a3afe1182942881
---

{{SeeCompatTable}}

**`wrap-inside`** は [CSS](/ja/docs/Web/CSS) のプロパティで、インラインボックスの内側で改行できるか、可能であれば改行を避けるべきかを指定します。

{{InteractiveExample("CSS デモ: wrap-inside")}}

```css interactive-example-choice
wrap-inside: auto;
```

```css interactive-example-choice
wrap-inside: avoid;
```

```html-nolint interactive-example
<section id="default-example">
  <p>
    会議は <span id="example-element">11 月 14 日（土曜日）</span>にメインホールで開催されます。
  </p>
</section>
```

```css interactive-example
p {
  border: 2px dashed #999999;
  font-size: 1.5rem;
  text-align: left;
  width: 20ch;
}

#example-element {
  background-color: rgba(255, 193, 7, 0.3);
}
```

## 構文

```css
/* キーワード値 */
wrap-inside: auto;
wrap-inside: avoid;

/* グローバル値 */
wrap-inside: inherit;
wrap-inside: initial;
wrap-inside: revert;
wrap-inside: revert-layer;
wrap-inside: unset;
```

### 値

- `auto`
  - : 適用中の改行ルールで許可されるボックス内の改行位置であれば、どこでも改行できます。これがデフォルトです。
- `avoid`
  - : ボックス内での改行を避けます。ブラウザーは、行内にほかの有効な改行位置がない場合だけ、ボックス内で改行します。テキストがボックス内で改行される場合は、`auto` と同じ改行ルールが適用されます。

## 解説

`wrap-inside` プロパティは、可能な限り、{{htmlelement("span")}} などのインラインボックスのコンテンツを 1 行にまとめます。これは、名前、日付、住所、製品名など、複数の行に分割されない方が読みやすい短い句に便利です。

インラインボックスに `wrap-inside: avoid` が設定されている場合、ブラウザーはボックス内で改行するのではなく、ボックスの前または後で改行することを優先します。ボックスが次の行に収まる場合、ボックス全体がその行に移動します。ボックスが改行せずにどの行にも収まらないほど長い場合は、ブラウザーはボックス内で改行します。まずボックスを新しい行に配置し、その後は `auto` の場合と同じ位置で改行します。

これは、ボックスに {{cssxref("white-space", "white-space: nowrap")}} （または {{cssxref("text-wrap-mode", "text-wrap-mode: nowrap")}}）を設定する場合とは異なります。設定すると、コンテンツがコンテナーからオーバーフローしても、ボックス内での改行が完全に防止されます。

`wrap-inside: avoid` のボックスが入れ子になっていて、ブラウザーがボックス内で改行する必要がある場合、内側のボックスの改行位置を使用する前に、外側のボックスの改行位置を使用します。

## 公式定義

{{cssinfo}}

## 形式文法

{{csssyntax}}

## 例

### 基本的な使い方

この例では、`wrap-inside` プロパティを使用して、ボックス内での改行を避け、フレーズを 1 行にまとめる方法を示します。

#### HTML

同じテキストを含むボックスを 2 個記述します。それぞれの日付は {{htmlelement("span")}} 要素で囲みます。各ボックスには異なるクラスを指定し、それを使用して異なる `wrap-inside` 値を適用します。

```html-nolint
<div class="container">
  <p class="auto">
    会議は <span class="date">11 月 14 日（土曜日）</span>にメインホールで開催されます。
  </p>
  <p class="avoid">
    会議は <span class="date">11 月 14 日（土曜日）</span>にメインホールで開催されます。
  </p>
</div>
```

#### CSS

段落を `20ch` の幅に設定し、日付に {{cssxref("background-color")}} を指定します。最初のボックスはデフォルト値の `auto` を使用し、2 番目のボックスは日付に `wrap-inside: avoid` を設定します。簡潔にするため、その他のスタイルは非表示にします。

```css
p {
  width: 20ch;
}

.date {
  background-color: wheat;
}

.avoid .date {
  wrap-inside: avoid;
}
```

```css hidden
.container {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}

p {
  margin: 0;
  padding: 0.5rem;
  border: 2px dashed #999999;
  font-size: 1.25rem;
}
```

```css hidden
@layer no-support {
  @supports not (wrap-inside: avoid) {
    body::before {
      content: "このブラウザーは wrap-inside プロパティに対応していません";
      background-color: wheat;
      display: block;
      text-align: center;
      padding: 1rem 0;
      margin-bottom: 1rem;
    }
  }
}
```

#### 結果

{{EmbedLiveSample("Basic usage", "", 200)}}

最初のボックスでは、ブラウザーは必要に応じて改行するため、日付が 2 行に分割される場合があります。

2 番目のボックスでは、ブラウザーは日付内での改行を避けます。代わりに日付の前で改行するため、日付全体が 1 行に表示されます。

### `white-space: nowrap`との比較

この例では、`wrap-inside: auto` と `wrap-inside: avoid` の効果を `white-space: nowrap` と比較します。

#### HTML

同じ内容の段落を 3 つ記述します。各段落には、1 行に収まりきらないほど長いフレーズを含めます。段落間の唯一の違いはクラス名です。

```html
<div class="container">
  <p class="default">
    私たちの住所は
    <span class="address">123 Long Street, Springfield, Anytown</span>です。
  </p>
  <p class="avoid">
    私たちの住所は
    <span class="address">123 Long Street, Springfield, Anytown</span>です。
  </p>
  <p class="nowrap">
    私たちの住所は
    <span class="address">123 Long Street, Springfield, Anytown</span>です。
  </p>
</div>
```

#### CSS

段落を `20ch` の幅に設定し、住所に {{cssxref("background-color")}} を指定します。最初のボックスはデフォルト値の `auto` を使用します。2 番目のボックスは住所に `wrap-inside: avoid` を設定し、最後のボックスは住所に `white-space: nowrap` を設定します。簡潔にするため、その他のスタイルは非表示にします。

```css
p {
  width: 20ch;
}

.address {
  background-color: wheat;
}

.avoid .address {
  wrap-inside: avoid;
}

.nowrap .address {
  white-space: nowrap;
}
```

```css hidden
.container {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}

p {
  margin: 0;
  padding: 0.5rem;
  border: 2px dashed #999999;
  font-size: 1.25rem;
}
```

```css hidden
@layer no-support {
  @supports not (wrap-inside: avoid) {
    body::before {
      content: "このブラウザーは wrap-inside プロパティに対応していません";
      background-color: wheat;
      display: block;
      text-align: center;
      padding: 1rem 0;
      margin-bottom: 1rem;
    }
  }
}
```

#### 結果

{{EmbedLiveSample("Comparing with white-space: nowrap", "", 300)}}

デフォルト値の `auto` を使用する最初のボックスでは、ブラウザーは必要に応じて単語間で改行するため、住所が最初の行から始まります。

2 番目のボックスでは、住所がどの行にも収まらないため、`wrap-inside: avoid` は住所をまとめて保持できません。代わりにブラウザーは住所を新しい行から開始し、ボックスからオーバーフローしないように、必要な箇所だけで内部を改行します。

最後のボックスでは、`white-space: nowrap` により住所内での改行がすべて防止されるため、ボックスからオーバーフローします。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{cssxref("text-wrap-mode")}}
- {{cssxref("white-space")}}
- {{cssxref("word-break")}}
- {{cssxref("overflow-wrap")}}
- [テキストの折り返しと区切り](/ja/docs/Web/CSS/Guides/Text/Wrapping_breaking_text)
- [CSS テキストモジュール](/ja/docs/Web/CSS/Guides/Text)

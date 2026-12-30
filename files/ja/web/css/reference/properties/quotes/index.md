---
title: "`quotes` プロパティ"
short-title: quotes
slug: Web/CSS/Reference/Properties/quotes
l10n:
  sourceCommit: 9137f8ccd1918ddf41ea1a3fa002e0354a82d001
---

[CSS](/ja/docs/Web/CSS) の **`quotes`** プロパティは、CSS の {{cssxref("content")}} プロパティの `open-quote` または `close-quote` キーワード値にブラウザーが使用する引用符を設定します。

{{InteractiveExample("CSS デモ: quotes")}}

```css interactive-example-choice
quotes: none;
```

```css interactive-example-choice
quotes: initial;
```

```css interactive-example-choice
quotes: "'" "'";
```

```css interactive-example-choice
quotes: "„" "“" "‚" "‘";
```

```css interactive-example-choice
quotes: "«" "»" "‹" "›";
```

```html interactive-example
<section id="default-example">
  <q id="example-element"
    >Show us the wonder-working <q>Brothers,</q> let them come out publicly—and
    we will believe in them!</q
  >
</section>
```

```css interactive-example
q {
  font-size: 1.2rem;
}
```

## 構文

```css
/* キーワード値 */
quotes: none;
quotes: auto;
quotes: match-parent;

/* <string> 値 */
quotes: "«" "»"; /* open-quote および close-quote をフランス語の引用符に設定 */
quotes: "«" "»" "‹" "›"; /* 2 レベルの引用符を設定 */

/* グローバル値 */
quotes: inherit;
quotes: initial;
quotes: revert;
quotes: revert-layer;
quotes: unset;
```

### 値

このプロパティは、次のキーワードのいずれかまたは空白区切りの `<string>` 値のリストで指定します。

- `none`
  - : {{cssxref("content")}} プロパティの `open-quote` および `close-quote` の値が、それぞれ `no-open-quote` と `no-close-quote` が設定されている場合と同様に、引用符を生成しないよう指定します。
- `auto`
  - : 親要素または祖先要素の [`lang`](/ja/docs/Web/HTML/Reference/Global_attributes/lang) 属性による継承された言語で、印刷上適切な引用符を使用するよう指定します。これが既定値です。
- `match-parent`
  - : 要素の言語が親要素と異なる場合でも、親要素と同じ引用符の組を使用するよう指定します。使用する開始・終了引用符のペアは、引用の入れ子レベルによって決まります。
- {{cssxref("&lt;string&gt;")}}
  - : `"«" "»" "‹" "›"` のように、空白区切りの文字列ペアのリストとして、1 組以上の引用符を指定します。各引用符は二重引用符 (`"`) または単一引用符 (`'`) で囲まれた文字列であり、空 (`""`) にすることもできます。各ペアでは、最初の文字列が `open-quote` 値として、2 番目の文字列が `close-quote` 値として使用されます。リストは偶数個の文字列で構成し、キーワードを含めることはできません。そうでない場合、宣言は不正になります。

    最初のペアは引用符の外側のレベルを表します。2 つ目のペアが存在する場合、それは最初の内側レベルを表します。次のペアは 2 つ目の内側レベルに使用される、といった具合に続きます。引用符の入れ子の深さがペアの数よりも大きい場合、`quotes` 値の最後のペアが繰り返されます。

## 解説

`quotes` プロパティは、{{cssxref("content")}} プロパティの `open-quote` および `close-quote` キーワードが使用する引用符を指定します。これには、ブラウザーが `open-quote` と `close-quote` を使用して引用符を追加する {{htmlelement("q")}} 要素が含まれます。

要素または擬似要素の {{cssxref("content")}} プロパティが [`<quote>`](/ja/docs/Web/CSS/Reference/Properties/content#引用符) 値に設定されている場合、`quotes` プロパティが関係します。
最も一般的な例は {{htmlelement("q")}} 要素です。ユーザーエージェントは要素の内容の前後に、それぞれ `content: open-quote` と `content: close-quote` を[生成コンテンツ](/ja/docs/Web/CSS/Reference/Properties/content)として追加します。

引用符として通常使用される文字は言語によって異なります。各言語には一般的に、通常の引用および他の引用内に入れ子になった引用を囲むための引用符のペアが 1 組以上あります。最初のペアは引用を囲み、次のペアはその中に入れ子になった引用を囲みます。

どのペアを使用するかは、引用の深さ、つまり入れ子レベルによって決まります。深さは、現在の出現箇所より前の生成テキスト全体での `open-quote` または `no-open-quote` の出現回数から、`close-quote` または `no-close-quote` の出現回数を引いたものです。深さが `0` の場合は最初のペア、`1` の場合は2番目のペアが使用されます。深さがペア数を超える場合は、最後のペアが繰り返し使用されます。

ほとんどの言語では通常、通常の引用と入れ子の引用に 2 組の引用符があります。例えば英語では、通常の引用に `“` と `”` を、より深い入れ子には `‘` と `’` を使用します。ドイツ語では `„` と `“`、次に `‚` と `‘` を、日本語では `「` と `」`、次に `『` と `』` を使用します。

`quotes` プロパティは継承されるため、入れ子の引用は、別の値を設定しない限り親と同じ引用符を使用します。例えば、`q q` セレクターブロック内で別の `quotes` 値を設定することもできます。別の値を設定しても入れ子の深さはリセットされません。使用するペアは、新しい値を設定した場所ではなく、文書全体での引用の入れ子の深さによって決まります。

### 言語に基づく引用符

`quotes` が `auto` に設定されているか既定値の場合、`<q>` 要素などの `open-quote` または `close-quote` が設定された生成コンテンツは、親要素の言語に応じた引用符を取得します。この言語は、親要素に [`lang`](/ja/docs/Web/HTML/Reference/Global_attributes/lang) 属性があればその属性で設定されます。属性がない場合は、`lang` 属性が設定された最寄りの祖先要素から継承します。引用自身の `lang` 属性は使用されません。これは、引用中のテキストの言語ではなく、周囲のテキストの引用符を使うのが一般的だからです。例えば英語の段落でフランス語のテキストを引用する場合、通常は英語の引用符が使用されます。

入れ子の各引用にも親要素の言語に応じた引用符が、入れ子レベルのペアを使用して付けられます。例えばドイツ語の引用 (`<q lang="de">`) が日本語の引用 (`<q lang="ja">`) 内にある文書（例えば `<html lang="en">` の文書）の場合、ドイツ語の引用には日本語の2番目レベルの引用符 (`『` と `』`) が、祖先の日本語の引用にはその祖先の第一レベルの引用符が使用されます。

### 入れ子の引用に 1 組の引用符を使用

`match-parent` の値を指定すると、要素の言語にかかわらず、要素の `open-quote` と `close-quote` の値は親要素と同じ組の引用符を使用します。入れ子の要素は、異なる言語であっても同じ組を継承します。親要素の `quotes` 値が `auto` の場合、その組は親要素の言語に応じた引用符になります。例えば英語の段落内にある日本語の引用が `match-parent` に設定されている場合、その内側のドイツ語の引用には英語の2番目レベルの引用符（`‘` と `’`）が使用されます。親要素にカスタムの引用符がある場合、入れ子の引用要素も同じ組を使用します。

### カスタムの引用符

`<string>` 値は、必要なだけのペアを持つカスタム引用符の組を定義します。文書内のすべての言語に同じスタイルの引用符を定義したり、深い入れ子ごとに異なる引用符を定義したり、引用符以外のコンテンツを挿入したりできます（[引用文および空の引用符としてのテキスト](#引用文および空の引用符としてのテキスト)を参照）。

引用符を引用中のテキストの言語に基づいて使用する場合は、カスタム引用符を指定した `quotes` を適用し、{{cssxref(":lang()")}} 擬似クラスを使用してその言語の引用を選択します。

```css
q:lang(fr) {
  quotes: "«" "»";
}
```

### 引用符の削除

`none` の値は、ブラウザーによる引用符の挿入を防ぎます。テキスト内に引用符が既にある場合や、引用を別の方法で表示する場合に便利です。`open-quote` と `close-quote` を `no-open-quote` と `no-close-quote` のキーワードと同様に動作させます。これらの値は、引用符を挿入せずに入れ子レベルを変更します。`quotes: none` が設定された第 1 レベルの引用では、生成コンテンツによる引用符は追加されませんが、入れ子レベルとして数えられるため、その内側に生成された引用符を持つ引用がある場合は第 2 レベルのペアを使用します。

## 公式定義

{{cssinfo}}

## 形式文法

{{csssyntax}}

## 例

### デフォルトの引用符と上書き

この例では、セマンティック HTML の `<q>` 要素によって提供されるデフォルトの引用符と、CSS の `quotes` プロパティで定義する引用符を比較します。

#### HTML

```html
<ul>
  <li>
    デフォルトの引用符:
    <p lang="ru">
      <q
        >Митч Макконнелл - это человек, который знает о России и ее влиянии
        меньше, чем даже Дональд Трамп, и <q>я ничего не знаю</q>, сказал
        Трамп</q
      >, - писал Раджу.
    </p>
  </li>
  <li class="specialQuotes">
    <code>quotes</code> プロパティで定義:
    <p lang="ru">
      <q
        >Митч Макконнелл - это человек, который знает о России и ее влиянии
        меньше, чем даже Дональд Трамп, и <q>я ничего не знаю</q>, сказал
        Трамп</q
      >, - писал Раджу.
    </p>
  </li>
</ul>
```

#### CSS

`quotes` の初期値は [`auto`](#auto)です。この例では、最初のリスト項目に `quotes: auto` を設定しているため、指定された言語の既定の引用符を使用します。これは、`quotes` プロパティを設定しない場合と同じです。2番目のリスト項目では、引用と入れ子の引用に使用する引用符を定義します。これらの引用符は、言語に関係なく、`specialQuotes` クラスを持つ要素の子孫に使用されます（子孫に設定された [`lang`](/ja/docs/Web/HTML/Reference/Global_attributes/lang) 属性値を含む）。

```css
li {
  quotes: auto;
}

.specialQuotes {
  quotes: "“" "”" "‘" "’";
}
```

#### 結果

{{EmbedLiveSample('default_quotes_and_overrides', "100%", 200)}}

既定では、ブラウザーは `<q>` 要素に言語固有の引用符を提供します。`quotes` プロパティが定義されている場合、指定された値がブラウザーの既定値を上書きします。`quotes` プロパティは継承されるため、`specialQuotes` クラスを持つ `<li>` に設定し、引用符を `<q>` 要素に適用しています。

それぞれの開始引用符と終了引用符は、入れ子の深さに基づいて、`quotes` の値にある文字列のいずれかに置き換えられます。

### auto の引用符

この例では、`quotes` の初期値である `auto` を使ったネイティブな引用の動作を示します。

#### HTML

```html
<ul>
  <li lang="ja">
    <q>これは日本語の引用です。</q>
  </li>
  <li lang="ru">
    <q>Это русская цитата</q>
  </li>
  <li lang="de">
    <q>Dies ist ein deutsches Zitat</q>
  </li>
  <li lang="en">
    <q>This is an English quote.</q>
  </li>
</ul>
```

#### CSS

```css
q {
  quotes: auto;
}
li:not(:last-of-type) {
  border-bottom: 1px solid;
}
```

```css hidden
li {
  padding: 0.5em 0;
}
```

#### 結果

{{EmbedLiveSample('Auto_quotes', "100%", 200)}}

[`lang`](/ja/docs/Web/HTML/Reference/Global_attributes/lang) 属性は、 `<q>` 自体ではなく、 `<q>` の親要素に配置されていることに注意してください。引用が周囲のテキストとは異なる言語で書かれている場合、その引用は、引用自体の言語ではなく、周囲のテキストの言語の引用符で引用するのが慣例です。

### 生成コンテンツによる方法

この例では、 `<q>` 要素を使用する代わりに、特定のクラス名を持つ各要素のコンテンツの前後に、 {{cssxref("::before")}} および {{cssxref("::after")}} 擬似要素に引用符を追加しています。

#### HTML

```html
<p>
  <span class="quote">I should be using quotes</span>, I thought,
  <span class="quote"
    >But why use semantic HTML elements when I can add classes to
    <span class="quote">ALL THE THINGS!</span>?
  </span>
</p>
```

#### CSS

```css
.quote {
  quotes: '"' '"' "'" "'";
}
.quote::before {
  content: open-quote;
}
.quote::after {
  content: close-quote;
}
```

#### 結果

{{EmbedLiveSample('With generated content', "100%", 80)}}

### 引用文および空の引用符としてのテキスト

この例では、引用符ではない `<string>` 値を使用します。引用符を追加する代わりに、話者を示す開始「引用符」を作成します。開始引用符がないため、終了引用符は空にします。

#### HTML

```html
<ul>
  <li><q data-speaker="karen">Hello</q></li>
  <li><q data-speaker="chad">Hi</q></li>
  <li><q data-speaker="karen">this conversation is not interesting</q></li>
  <li>
    <q data-speaker="pat"
      >OMG! <q>Hi</q>? Seriously? at least <q>hello</q> is five letters long.</q
    >
  </li>
</ul>
```

#### CSS

それぞれの `quotes` 値では、開始の「引用符」を話者を示す文字列にし、終了引用符を空の文字列にします（視覚的に閉じるものがないためです）。一方、入れ子の引用には `auto` を設定します。`auto` を使用すると、入れ子の引用は、親要素から継承した言語で通常使われる入れ子用の引用符で囲まれます。`quotes` は継承されますが、入れ子の `<q>` 要素には `auto` を再設定するため、親要素で設定した話者の文字列ではなく、その言語の引用符が使われます。話者を示す文字列は第一レベルの引用符なので、入れ子の `<q>` 要素は第二レベルの引用符となり、その言語の第二レベルの引用符で囲まれます。

```css
[data-speaker="karen" i] {
  quotes: "She said: " "";
}
[data-speaker="chad" i] {
  quotes: "He said: " "";
}
[data-speaker="pat" i] {
  quotes: "They said: " "";
}
[data-speaker] q {
  quotes: auto;
}
```

```css hidden
li {
  padding: 0.5em 0;
}
```

#### 結果

{{EmbedLiveSample('Text as quotes and empty quotes', "100%", 200)}}

### 異なる言語における入れ子の引用

この例では、異なる言語の引用の中に入れ子になった引用について、カスタム引用符の有無とともに `auto` と `match-parent` を比較します。

#### HTML

以下のリスト項目は、それぞれ英語の段落内で日本語の引用、日本語の引用内でドイツ語の引用、ドイツ語の引用内でフランス語の引用を示します。各引用文のテキストには言語名が記されているため、どの引用符が使われるか確認できます。

最初の 2 つのリスト項目では、外側の引用にデフォルトの引用符を使用します。最後の 2 つのリスト項目には `custom` クラスがあり、これを使ってカスタム引用符を設定します。

```html
<ul>
  <li class="auto">
    <code>auto</code>:
    <p lang="en">
      English
      <q lang="ja"
        >日本語 <q lang="de">Deutsch <q lang="fr">français</q></q></q
      >
    </p>
  </li>
  <li class="match-parent">
    <code>match-parent</code>:
    <p lang="en">
      English
      <q lang="ja"
        >日本語 <q lang="de">Deutsch <q lang="fr">français</q></q></q
      >
    </p>
  </li>
  <li class="custom auto">
    <code>auto</code> とカスタム引用符:
    <p lang="en">
      English
      <q lang="ja"
        >日本語 <q lang="de">Deutsch <q lang="fr">français</q></q></q
      >
    </p>
  </li>
  <li class="custom match-parent">
    <code>match-parent</code> とカスタム引用符:
    <p lang="en">
      English
      <q lang="ja"
        >日本語 <q lang="de">Deutsch <q lang="fr">français</q></q></q
      >
    </p>
  </li>
</ul>
```

#### CSS

`custom` クラスは 2 レベルの引用符を設定し、外側の引用はそれを継承します。最初のカスタム例の `auto` ルールでは `q q` セレクターを使用します。このセレクターは、別の `<q>` 要素内に入れ子になった `<q>` 要素だけに一致するため、外側の引用は継承した引用符を維持します。2 つ目のカスタム例では、すべての引用に適用される `match-parent` ルールを使用します。そのため、外側の引用は段落から引用符を取得し、入れ子の引用はその引用符の組を継承します。

```css
.custom {
  quotes: "$" "&" "#" "@";
}

.auto q q {
  quotes: auto;
}

.match-parent q {
  quotes: match-parent;
}
```

```css hidden
li {
  padding: 0.5em 0;
}

p {
  margin: 0.25em 0 0;
}

@supports not (quotes: match-parent) {
  body::before {
    content: "このブラウザーは quotes プロパティの match-parent 値に対応していません。";
    background-color: wheat;
    display: block;
    text-align: center;
    padding: 1rem 0;
  }
}
```

#### 結果

{{EmbedLiveSample("異なる言語における入れ子の引用", "100%", 380)}}

`auto` の場合、入れ子の各引用は親要素の言語に応じた引用符を使用します。

- 日本語の引用は `lang="en"`（英語）の段落内にあるため、英語の引用符 (`“` と `”`) を使用します。カスタム引用符の場合は、リスト項目から継承したカスタム引用符の最初のペア (`$` と `&`) を使用します。
- ドイツ語の引用は日本語の引用 (`lang="ja"`) 内にあるため、日本語の第二レベルの引用符（`『` と `』`）を使用します。カスタム引用符の場合も同じです。`auto` によってカスタム引用符が置き換えられるためです。
- フランス語の引用はドイツ語の引 ()`lang="de"`) 内にあるため、ドイツ語の第二レベルの引用符 (`‚` と `‘`) を使用します。カスタム引用符の場合も同じです。

`match-parent` の場合、入れ子の引用は外側の引用と同じ組の引用符を使用します。

- 日本語の引用は `lang="en"`（英語）の段落内にあるため、英語の引用符を使用します。これは外側の引用なので、最初のペア（`“` と `”`）を使用します。カスタム引用符の場合、段落はリスト項目から継承したカスタム引用符を持つため、日本語の引用はその組の最初のペア（`$` と `&`）を使用します。
- ドイツ語とフランス語の引用は `lang` 属性が異なりますが、英語の引用符を継承するため、英語の第二レベルの引用符 (`‘` と `’`) を使用します。カスタム引用符の場合はカスタムの組を継承します。ドイツ語の引用は 2 つ目のペア (`#` と `@`) を使用し、ペア数を超える深さにあるフランス語の引用は最後のペアを再利用します (`#` と `@`)。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [CSS 生成コンテンツ](/ja/docs/Web/CSS/Guides/Generated_content)モジュール
- {{Cssxref("contain")}}
- {{Cssxref("content")}}

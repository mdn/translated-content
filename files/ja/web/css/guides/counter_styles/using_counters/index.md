---
title: CSS カウンターの使用
short-title: カウンターの使用
slug: Web/CSS/Guides/Counter_styles/Using_counters
l10n:
  sourceCommit: 7484d45816002fbf082a59c5d95c38a1eb2b2e4b
---

**CSS カウンター**では、文書内の位置に基づいてコンテンツの表示方法を調整することができます。
例えば、ウェブページ内の見出し番号を自動的に振ったり、順序付きリストの番号を変更したりするのに使用することができます。

カウンターは本質的には、CSS が管理する変数です。CSS のルールによって値が増減し、何回使用されたかを追跡します。要素のカウンター値には、次の要素が影響します。

1. カウンターは親要素から[継承](#カウンターの継承と伝播)したり、前の兄弟要素から受け取ったりします。
2. 新しいカウンターは {{cssxref("counter-reset")}} プロパティを用いて作成します。
3. カウンターは {{cssxref("counter-increment")}} プロパティで進めます。
4. カウンターは {{cssxref("counter-set")}} プロパティで値を直接設定することができます。

独自の名前付きカウンターを定義することも、すべての順序付きリストにデフォルトで作成される `list-item` カウンターを操作することもできます。

## カウンターの使用

カウンターを使用するには、最初に必ず {{cssxref("counter-reset")}} プロパティで値を初期化する必要があります。
カウンター値は、 {{cssxref("counter-increment")}} プロパティを使用して増減させることができ、 {{cssxref("counter-set")}} プロパティを使用して特定の値に直接設定することができます。
カウンターの現在の値は、 {{cssxref("counter()")}} または {{cssxref("counters()")}} 関数を使用して表示することができ、通常は[擬似要素](/ja/docs/Web/CSS/Reference/Selectors/Pseudo-elements)の {{CSSxRef("content")}} プロパティ内に表示されます。

カウンターは、ボックスを生成する要素でのみ設定、リセット、インクリメントできます。
例えば、要素の `display` が `none` に設定されている場合、その要素に対するカウンター操作は無視されます。

カウンターのプロパティは、スタイルの包含を使用して特定の要素に限定することができます。スタイルの包含については、 {{cssxref("contain")}} プロパティで詳しく説明されています。

### カウンター値の操作

CSS カウンターを使用するには、まず {{cssxref("counter-reset")}} プロパティで値を初期化する必要があります。
このプロパティは、カウンター値を任意の特定の値に変更するために使用することもできます。

次の宣言は、`section` という名前のカウンターをデフォルト値 (`0`) に初期化します。

```css
counter-reset: section;
```

複数のカウンターを初期化することもできます。任意でそれぞれに初期値を指定することができます。
次の宣言は、`section` と `topic` のカウンターをデフォルト値に、`page` のカウンターを `3` に初期化します。

```css
counter-reset: section page 3 topic;
```

初期化されると、カウンター値は {{cssxref("counter-increment")}} で増加させたり減少させたりすることができます。
例えば、次の宣言は、それぞれの `<h3>` 要素で `section` カウンターの値を `1` 増加させます。

```css
h3 {
  counter-increment: section;
}
```

カウンター名の後に、増加量または減少量を指定できます。正の数または負の数を指定できますが、整数が指定されていない場合のデフォルト値は `1` です。

増加または減少させる以外に、{{cssxref("counter-set")}} プロパティを使用して明示的に値を設定することができます。

```css
.done {
  counter-set: section 20;
}
```

カウンター名に `none`、`inherit`、`initial` は指定できません。これらを指定すると宣言は無視されます。

### カウンターの表示

カウンター値は、{{cssxref("content")}} プロパティで {{cssxref("counter()")}} 関数または {{cssxref("counters()")}} 関数を使用して表示できます。

例えば、次の宣言は `counter()` を使用して、各 `<h3>` 見出しの前に `Section <数値>:` というテキストを付けます。ここで `<数値>` は、カウントの値を 10 進数（デフォルトの表示スタイル）で表したものです。

このコードは {{htmlelement("body")}} 要素に `section` という名前のカウンターを作成し、初期値を `0` に設定します。各 `<h3>` 要素でカウンター値を `1` 増加させます。各 `<h3>` 見出しのコンテンツの前には、`section` カウンターのデフォルトの 10 進数値である `<n>` を使って `Section <n>:` を表示します。

```css
body {
  counter-reset: section;
}

h3 {
  counter-increment: section;
}

h3::before {
  content: "Section " counter(section) ": ";
}
```

### `counter()` と `counters()` の比較

{{cssxref("counter()")}} 関数は、内側レベルの番号付けに親レベルのコンテキストが含まれない時に使用します。
例えば、それぞれの内側のレベルは 1 からやり直します。

```plain
1 One
  1 Nested one
  2 Nested two
2 Two
  1 Nested one
  2 Nested two
  3 Nested three
3 Three
```

{{cssxref("counters()")}} 関数は、内側のレベルのカウントに親レベルのカウントが含まれる場合に使用されます。
例えば、これを使用すると次のように節をレイアウトすることができます。

```plain
1 One
  1.1 Nested one
  1.2 Nested two
2 Two
  2.1 Nested one
  2.2 Nested two
  2.3 Nested three
3 Three
```

{{cssxref("counter()")}} 関数には `counter(<カウンター名>)` と `counter(<カウンター名>, <カウンタースタイル>)` の 2 つの形式があります。
生成される文字列は、その擬似要素のスコープにある指定された名前の最も内側にあるカウンター値です。

{{cssxref("counters()")}} 関数にも、`counters(<カウンター名>, <区切り文字>)` と `counters(<カウンター名>, <区切り文字>, <カウンタースタイル>)` の 2 つの形式があります。
生成される文字列は、その擬似要素のスコープにある指定された名前のすべてのカウンター値を、外側から内側へ、指定された文字列 (`<区切り文字>`) で区切ったものです。

どちらの関数でも、カウンターは指定された `<カウンタースタイル>` で表示されます（デフォルトでは `decimal` です）。
{{cssxref("list-style-type")}} の値、または[カスタムスタイル](/ja/docs/Web/CSS/Guides/Counter_styles)を使用できます。

`counter()` 関数と `counters()` 関数の使用例は、それぞれ後述する[基本例](#基本例)と[入れ子のカウンター](#入れ子のカウンター)の節にあります。

### 逆行カウンター

逆行カウンターは、カウントアップ（インクリメント）ではなく、カウントダウン（デクリメント）を目的としたものです。
逆行カウンターは `reversed()` という関数記法を使って {{cssxref("counter-reset")}} でカウンターの名前を指定する際に作成します。

逆行カウンターのデフォルトの初期値は要素数です（通常のカウンターのデフォルト値は `0` です）。
これにより、要素数から 1 までカウントダウンするカウンターを実装することができます。

例えば、`section` という名前の逆行カウンターをデフォルトの初期値で作成するには、次の構文を使用します。

```css
counter-reset: reversed(section);
```

もちろん、初期値は自由に指定できます。

{{cssxref("counter-increment")}} に負の値を指定すると、カウンター値が減少します。

> [!NOTE]
> 逆行ではないカウンターを減少させるには、 {{cssxref("counter-increment")}} を使うこともできます。
> 逆行カウンターを使用する主な利点は、デフォルトの初期値と、`list-item` カウンターが逆行カウンターを自動的に減少させることです。

### カウンターの継承と伝播

各要素または擬似要素には、その要素の範囲内にあるカウンターのセットがあります。セット内の初期カウンターは、要素の親要素と直前の兄弟要素から受け取ります。カウンター値は、前の兄弟要素の最後の子孫要素、最後の兄弟要素、または親要素から受け取ります。

要素がカウンターを宣言すると、親から受け取った同じ名前のカウンターの内側に入れ子になります。親に同じ名前のカウンターがない場合、カウンターはそのまま要素のカウンターセットに追加されます。前の兄弟要素から受け取った同じ名前のカウンターは、要素のカウンターセットから除去されます。

{{cssxref("counter()")}} 関数は、指定された名前の最も内側のカウンターを取得します。{{cssxref("counters()")}} 関数は、指定された名前のカウンター階層全体を取得します。

次の例では、`primary` という名前の継承されたカウンターと、`secondary` という名前の兄弟カウンターを示します。すべての `<div>` 要素で `counters()` 関数を使ってカウンターを表示します。カウンターはすべて `counter-reset` プロパティで作成されており、どれもインクリメントされていない点に注意してください。

```html
<section>
  counter-reset: primary 3
  <div>A</div>
  <div>B</div>
  <div>C</div>
  <div class="same-primary-name">D</div>
  <span> counter-reset: primary 6</span>
  <div>E</div>
  <div class="new-secondary-name">F</div>
  <span> counter-reset: secondary 5</span>
  <div>G</div>
  <div>H</div>
  <div class="same-secondary-name">I&nbsp;</div>
  <span> counter-reset: secondary 10</span>
  <div>J&nbsp;</div>
  <div>K</div>
  <section></section>
</section>
```

```css hidden
.same-primary-name,
.new-secondary-name,
.same-secondary-name {
  display: inline-block;
}

@counter-style style {
  system: numeric;
  symbols: "" "1" "2" "3" "4" "5" "6" "7" "8" "9" "10";
}
```

親要素に `primary` カウンターを作成し、次に `D` に新しい `primary` カウンターを作成します。`F` に `secondary` カウンターを作成し、`I` で兄弟要素から受け取った `secondary` カウンターを上書きします。

```css
section {
  counter-reset: primary 3;
}

div::after {
  content: " ('primary' カウンター: " counters(primary, "-", style)
    ", 'secondary' カウンター: " counters(secondary, "-", style) ")";
  color: blue;
}

.same-primary-name {
  counter-reset: primary 6;
}

.new-secondary-name {
  counter-reset: secondary 5;
}

.same-secondary-name {
  counter-reset: secondary 10;
}
```

{{EmbedLiveSample("Counter inheritance and propagation", "100%", 250)}}

この `section` 要素は、`primary` というカウンターを値 `3` で初期化し、すべての子 `<div>` 要素は継承された `primary` カウンターを受け取ります。要素 `D` は、親から受け取ったカウンターの内側に、新しい `primary` カウンター（値は `6`）を作成します。そのため、この要素には `primary` という名前のカウンターが 2 つあり、値は `3` と `6` です。

要素 `F` は `secondary` カウンター（値は `5`）を初めて作成し、このカウンターを次の兄弟要素 `G` に渡します。要素 `G` はこのカウンターを次の要素 `H` に渡します。次に、要素 `I` は同じ名前の新しい `secondary` カウンター（値は `10`）を作成します。このとき、前の兄弟要素 `H` から受け取った `secondary` カウンター（値は `5`）を取り除き、自身のカウンターを `J` に渡します。

### counter-set と counter-reset の違い

{{cssxref("counter-set")}} プロパティは既存のカウンターを更新します。その名前のカウンターがない場合は、新しいカウンターを作成します。{{cssxref("counter-reset")}} プロパティは常に新しいカウンターを作成します。

次の例では、親リストの中に 2 つの子リストがあります。それぞれのリスト項目には、`item` という名前のカウンターで番号を付けます。最初の子リストは {{cssxref("counter-set")}} プロパティを使い、2 つ目の子リストは {{cssxref("counter-reset")}} プロパティを使って `item` カウンターを変更します。

```html
<ul class="parent">
  <li>A</li>
  <li>B</li>
  <li>
    C （`counter-set` でカウンターを更新）
    <ul class="sub-list-one">
      <li>sub-A</li>
      <li>sub-B</li>
    </ul>
  </li>
  <li>D</li>
  <li>
    E （`counter-reset` で新しいカウンターを作成）
    <ul class="sub-list-two">
      <li>sub-A</li>
      <li>sub-B</li>
      <li>sub-C</li>
    </ul>
  </li>
  <li>F</li>
  <li>G</li>
</ul>
```

```css hidden
ul {
  list-style: none;
}
```

`.parent` に新しいカウンターを作成し、それぞれのリスト項目でインクリメントして、生成コンテンツを使って番号を表示します。`.sub-list-one` では `counter-set` で既存のカウンター値を更新し、`.sub-list-two` では `counter-reset` で値をリセットします。

```css
.parent {
  counter-reset: item 0;
}

li {
  counter-increment: item;
}

li::before {
  content: counter(item) " ";
}

.sub-list-one {
  counter-set: item 10;
}

.sub-list-two {
  counter-reset: item 0;
}
```

{{EmbedLiveSample("Difference between counter-set and counter-reset", "100%", 300)}}

最初の子リストは `11` から始まり、その番号は親リスト内で続きます。これは、`counter-set` プロパティが `.parent` で宣言されたものと同じ `item` カウンターを更新するためです。2 つ目の子リストは `1` から始まり、その後の親リスト項目には番号が引き継がれません。これは、`counter-reset` プロパティが同じ名前の新しいカウンターを作成するため、親リスト項目が元のカウンターを使い続けるためです。

### リストアイテムのカウンター

{{HTMLElement("ol")}} 要素で作成される順序付きリストは、暗黙のうちに `list-item` という名前のカウンターを持っています。

他のカウンターと同様に、`list-item` カウンターのデフォルトの初期値は、順方向では `0`、逆行では項目数です。
作者が作成したカウンターとは異なり、`list-item` カウンターは、逆行カウンターかどうかに応じてリスト項目ごとに自動で `1` ずつ増加または減少します。

`list-item` カウンターを使用すると、CSS で順序付きリストのデフォルトの動作を操作できます。
例えば、デフォルトの初期値を変更したり、{{cssxref("counter-increment")}} を使用してリスト項目の増加または減少の方法を変更したりできます。

## 例

### 基本例

この例では、それぞれの見出しの先頭に「第 [カウンター値] 章:」を追加します。

#### HTML

3 つの `<h3>` 要素を含めます。

```html
<h3>導入</h3>
<h3>本文</h3>
<h3>結論</h3>
```

#### CSS

`section` という名前のカウンターを作成し、初期値はデフォルトの `0` とします。それぞれの `<h3>` で `section` カウンターの値を `1` 増加させ、各 `<h3>` のコンテンツの前に「Section」、`section` カウンターの値、コロンを表示します。

```css
body {
  counter-reset: section;
}

h3::before {
  counter-increment: section;
}
h3::before {
  content: "第 " counter(section) " 章: ";
}
```

#### 結果

{{EmbedLiveSample("Basic_example", "100%", 150)}}

### 逆行カウンター

この例では、前の例と同じ HTML を使い、逆行カウンターで要素に 3 から 1 まで番号を付けます。

```html hidden
<h3>導入</h3>
<h3>本文</h3>
<h3>結論</h3>
```

#### CSS

`reversed()` 関数で `section` という名前のカウンターを作成し、初期値はデフォルトにします。それぞれの `<h3>` で `section` カウンターの値を `1` 減少させると、集合内の最後の要素のカウンター値は `1` になります。[生成コンテンツ](/ja/docs/Web/CSS/Guides/Generated_content)を使って、各 `<h3>` のコンテンツの前に「第 [カウンター値] 章:」を表示します。

```css
body {
  counter-reset: reversed(section);
}

h3 {
  counter-increment: section -1;
}
h3::before {
  content: "第 " counter(section) " 章: ";
}
```

```css hidden
@supports not (counter-reset: reversed(section)) {
  body::before {
    content: "このブラウザーは reversed() 関数に対応していません。";
    background-color: wheat;
    display: block;
    text-align: center;
    padding: 1rem 0;
  }
}
```

#### 結果

{{EmbedLiveSample("Reversed counter", "100%", 150)}}

### より詳細な例

カウンターは、必ずしも進めるたびに表示する必要はありません。
この例ではすべてのリンクをカウントしますが、テキストのないリンクにだけ生成コンテンツとしてカウンターを表示します。

#### HTML

3 つの段落とそれぞれのリンクを含めます。最初と最後のリンクにはテキストがありません。

```html
<p>参照: <a href="https://www.mozilla.org/" aria-label="Mozilla"></a></p>
<p>忘れずに<a href="contact-me.html">メッセージを残す</a>！</p>
<p>
  こちらも参照: <a href="https://developer.mozilla.org/" aria-label="MDN"></a>
</p>
```

#### CSS

`:root` にカウンターを作成して初期化し、すべてのリンクでインクリメントします。リンクが {{cssxref(":empty")}} の場合にのみコンテンツを生成します。

```css
:root {
  counter-reset: link;
}

a[href] {
  counter-increment: link;
}

a[href]:empty::after {
  content: "[" counter(link) "]";
}
```

#### 結果

{{EmbedLiveSample("A_more_elaborate_example", "100%", 150)}}

### 入れ子のカウンター

CSS カウンターはアウトラインのリストを作成するのには特に便利で、子要素でカウンターの新しいインスタンスが自動的に生成されます。
{{cssxref("counters()")}} 関数を使用すると、入れ子になったカウンターの階層間に区切りテキストを挿入できます。

#### HTML

```html-nolint
<ol>
  <li>アイテム</li>          <!-- 1     -->
  <li>アイテム               <!-- 2     -->
    <ol>
      <li>アイテム</li>      <!-- 2.1   -->
      <li>アイテム</li>      <!-- 2.2   -->
      <li>アイテム           <!-- 2.3   -->
        <ol>
          <li>アイテム</li>  <!-- 2.3.1 -->
          <li>アイテム</li>  <!-- 2.3.2 -->
        </ol>
        <ol>
          <li>アイテム</li>  <!-- 2.3.1 -->
          <li>アイテム</li>  <!-- 2.3.2 -->
          <li>アイテム</li>  <!-- 2.3.3 -->
        </ol>
      </li>
      <li>アイテム</li>      <!-- 2.4   -->
    </ol>
  </li>
  <li>アイテム</li>          <!-- 3     -->
  <li>アイテム</li>          <!-- 4     -->
</ol>
<ol>
  <li>アイテム</li>          <!-- 1     -->
  <li>アイテム</li>          <!-- 2     -->
</ol>
```

#### CSS

それぞれの `<ol>` 要素で `section` カウンターの新しいインスタンスを作成し、各 `<li>` では現在のインスタンスだけをインクリメントします。{{cssxref("counters()")}} 関数を使って、すべての `section` カウンターの値をピリオドで区切って結合します。

```css
ol {
  counter-reset: section;
  list-style-type: none;
}

li {
  counter-increment: section;
}

li::before {
  content: counters(section, ".") " ";
}
```

#### 結果

{{EmbedLiveSample("Nested_counters", "100%", 350)}}

## 仕様書

{{Specifications}}

## 関連情報

- {{cssxref("contain")}}
- {{cssxref("counter-reset")}}
- {{cssxref("counter-set")}}
- {{cssxref("counter-increment")}}
- {{cssxref("@counter-style")}}
- [CSS カウンタースタイル](/ja/docs/Web/CSS/Guides/Counter_styles)モジュール
- [CSS リストとカウンター](/ja/docs/Web/CSS/Guides/Lists)モジュール

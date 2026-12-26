---
title: タイムライン範囲名を理解する
slug: Web/CSS/Guides/Scroll-driven_animations/Timeline_range_names
l10n:
  sourceCommit: e5cd1cab36e2fdcf5dfe28e10b0a7cb235354e62
---

デフォルトでは、[ビュー進行タイムライン](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines#ビュー進行タイムライン)は要素をスクロールポート全体にわたって追跡します。アニメーションタイムラインは、要素の先頭端の最初のピクセルがスクロールポートの末尾端を通過した時に開始し、要素の末尾端がスクロールポートの先頭端を通過した時に終了します。このデフォルトのアニメーション添付範囲は変更できます。例えば、対象要素がスクロールポート内に完全に入った時だけビュー進行タイムラインを開始するよう制限できます。

このガイドでは、タイムライン範囲名を変更する方法、特にさまざまなタイムライン範囲名、その意味、および使い方を説明します。

アニメーションタイムラインを名前付きアニメーションタイムライン範囲の特定の部分に制限することについては、[スクロールアニメーションのインセットガイド](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timeline_insets)で説明しています。

## ビュー進行タイムライン入門

[CSS アニメーション](/ja/docs/Web/CSS/Guides/Animations)は、要素に {{cssxref("@keyframes")}} アニメーションを、{{cssxref("animation-name")}} プロパティ（または一括指定の {{cssxref("animation")}} プロパティ）をで結合することで作成します。キーフレームはアニメーションの動作を定義し、{{cssxref("animation-timeline")}} は要素がそれらのキーフレームをどのタイミングと方法で進行するかを決定します。

デフォルトでは、アニメーションのタイムラインは文書のデフォルトの時間ベースの {{domxref("DocumentTimeline")}} です。[CSS スクロール駆動アニメーション](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines)では、時間の経過ではなく、ユーザーによるスクロール（[スクロール進行タイムライン](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines#スクロール進行タイムライン)）または要素の可視性（[ビュー進行タイムライン](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines#ビュー進行タイムライン)）によって、アニメーションのタイムライン、つまり進行が駆動されます。

ビュー進行タイムラインでは、キーフレームの進行は、スクロールコンテナー内で対象要素がどの程度可視であるか、およびスクロールコンテナー内での位置に関連付けられます。要素がビューポートに入ると、タイムラインは進行します。ユーザーがスクロール方向を逆にすると、タイムラインも逆方向に進行します。つまり、要素が表示領域に入るか外れるかに応じて、タイムラインはそれぞれ進行または逆進します。アニメーションは、対象がスクロールポート内で可視である場合にのみ発生します。要素が表示されている間にスクロールが停止すると、アニメーションは一時停止します。

### デフォルトのビュー進行タイムライン

デフォルトでは、[ビュー進行タイムライン](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines#ビュー進行タイムライン)の進行は、追跡対象の先頭端がスクロールポートの末尾端と交差した時に開始し、対象の末尾端がスクロールポートの先頭端から外れた時に終了します。縦スクロールの場合、これは対象とスクロールポートの上端と下端です。横スクロールの場合は、書字方向に応じて左右または右左の端になります。

```html hidden live-sample___initial live-sample___entry_exit live-sample___inset_cover live-sample___contains live-sample___inset_contain live-sample___cover_contain live-sample___entry_crossing live-sample___exit_crossing
<main>
  <article>
    <p>&nbsp;</p>
    <p>&nbsp;</p>
    <p>下へスクロール ⇩</p>
    <p>&nbsp;</p>
    <p>&nbsp;</p>
    <section class="one animated_element">
      <div>
        <i>アニメーション要素</i>
        <span></span>
      </div>
    </section>
    <section class="double">
      <div>
        <i id="A" class="animated_element">A</i>
        <i id="B" class="animated_element">B</i>
      </div>
    </section>
    <p>&nbsp;</p>
    <p>&nbsp;</p>
    <p>&nbsp;</p>
    <p>&nbsp;</p>
    <p>上へスクロール ⇧</p>
  </article>
</main>
```

```html hidden live-sample___initial live-sample___entry_exit live-sample___inset_cover live-sample___contains live-sample___inset_contain live-sample___cover_contain live-sample___entry_crossing live-sample___exit_crossing
<fieldset>
  <legend>アニメーション要素の高さを選択</legend>

  <label><input name="height" value="50" type="radio" checked /> 50px</label>
  <label><input name="height" value="250" type="radio" /> 250px</label>
  <label><input name="height" value="500" type="radio" /> 500px</label>
</fieldset>
```

```css hidden live-sample___initial live-sample___entry_exit live-sample___inset_cover live-sample___contains live-sample___inset_contain live-sample___cover_contain live-sample___entry_crossing live-sample___exit_crossing
:root {
  --animElHeight: 50px;
  --animElHeightWord: "50px";
}
body:has(input[value="250"]:checked) {
  --animElHeight: 250px;
  --animElHeightWord: "250px";
}
body:has(input[value="500"]:checked) {
  --animElHeight: 500px;
  --animElHeightWord: "500px";
}
main {
  padding: 20px 0 0 20px;
  margin-bottom: 2em;
}
article {
  outline: 3px dashed;
  width: 500px;
  margin: auto;
  overflow: scroll;
  position: relative;
  height: 250px;
  box-sizing: content-box;
}

p {
  padding: 10px;
  margin: 10px;
}

section {
  --clr: yellow;
  --words: "アニメーション未開始";
  position: relative;
  margin: 20px;
  text-align: center;
}
.one,
.double i {
  animation: showAnim step-end 1 forwards;
  animation-timeline: view();
}
i {
  background-color: hsl(from var(--clr) h s calc(l * 1.4));
  display: block;
  height: var(--animElHeight);
  line-height: var(--animElHeight);
}
span {
  background-color: hsl(from var(--clr) h s 90%);
  border: 5px solid hsl(from var(--clr) h s 20%);
  min-width: 250px;
  height: 30px;
  line-height: 30px;
}
span,
i {
  font-family: sans-serif;
  font-size: 1.5rem;
}
span::before {
  content: var(--words);
}
span {
  position: fixed;
  top: 10px;
  left: 10px;
  padding: 10px;
}
i::after {
  content: " ( " var(--animElHeightWord) " )";
}
label {
  padding-right: 2em;
}
legend {
  margin-top: 2em;
}

@keyframes showAnim {
  from {
    --clr: green;
    --words: "現在アニメーション中";
  }
  to {
    --clr: red;
    --words: "アニメーション完了";
  }
}
body::before {
  display: block;
  text-align: center;
  font-family: sans-serif;
  font-size: 1.5rem;
}

@layer no-support {
  @supports not (animation-timeline: view()) {
    body::after {
      content: "このブラウザーはビュー進行スクロールに対応していません。";
      background-color: wheat;
      display: block;
      text-align: center;
      padding: 1rem 0;

      position: absolute;
      inset: 0;
      bottom: auto;
    }
  }
}
```

```css hidden live-sample___initial live-sample___inset_cover live-sample___contains live-sample___inset_contain
.double {
  display: none;
}
```

```css hidden live-sample___cover_contain live-sample___entry_crossing live-sample___exit_crossing live-sample___entry_exit
.one {
  display: none;
}
.double div {
  display: flex;
  gap: 10px;
}
```

次の例で下へスクロールしてみてください。アニメーション要素の高さにかかわらず、アニメーション要素の上端がスクロールコンテナーの下端と揃った時点でアニメーションが開始し、下端がコンテナーの上端と揃った時点で `100%` の進行に達して終了することを確認してください。

{{EmbedLiveSample("initial", "100%", "400")}}

スクロールコンテナーの書字方向とスクロール方向によって、スクロールコンテナーの先頭端と末尾端が決まります。

## アニメーション添付範囲

デフォルトでは、対象要素の一部でも表示されている間、要素全体がアニメーションします。つまり、デフォルトの**アニメーション添付範囲**は、スクロールコンテナーの高さと対象要素の高さの合計で、その追加分の高さはスクロールの末尾端側にあります。

前の例では、スクロールコンテナーの高さは `250px`、アニメーション要素の高さはデフォルトで `50px` です。そのため、縦方向のアニメーション添付範囲は `300px` になります。対象を `250px` に設定すると範囲は `500px` になり、要素を `500px` に設定するとアニメーション添付範囲のサイズは `750px` になります。

[CSS スクロール駆動アニメーション](/ja/docs/Web/CSS/Guides/Scroll-driven_animations)モジュールは、さまざまなアニメーション添付範囲を定義する仕組みを提供します。{{cssxref("animation-range-start")}} プロパティと {{cssxref("animation-range-end")}} プロパティは、一括指定の {{cssxref("animation-range")}} プロパティでも設定でき、アニメーション範囲の先頭端と末尾端の添付範囲、およびそれぞれの端からのインセットを定義します。

animation-range プロパティは、キーワード `normal`、{{cssxref("timeline-range-name")}}、{{cssxref("length-percentage")}}、または `<timeline-range-name>` と `<length-percentage>` の組み合わせを受け入れます。このガイドでは、値の `<timeline-range-name>` 要素の値だけを説明します。

`20%` や `100px` などの length-percentage 値は、名前付きアニメーション添付範囲から指定量だけアニメーションタイムラインを内側にずらします。デフォルト値は `0` です。これは[タイムラインインセットの理解](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timeline_insets)で説明しています。

## タイムライン範囲名

`<timeline-range-name>` 値型は、`cover`、`contain`、`entry`、`exit`、`entry-crossing`、`exit-crossing` の 6 個のキーワードを受け入れます。それぞれは定義済みの「名前付きタイムライン範囲」を表します。名前付きタイムライン範囲とは、アニメーションタイムラインの名前付き区間です。これらのキーワードにより、開発者はオフセットの基準となるアニメーション添付範囲を設定できます。区間の先頭は範囲内の進行 `0%`、末尾は進行 `100%` として表されます。これらの位置は、使用する名前付き範囲によって異なります。

### cover

前の例のアニメーション添付範囲はすべて範囲全体を「カバー」します。この範囲はビュー進行タイムラインの全範囲を表します。進行 `0%` は、対象の先頭境界端がスクロールポートの末尾端と揃う位置を表し、進行 `100%` は対象の末尾境界端がスクロールポートの先頭端に達する位置を表します。既に説明したように、`cover` 範囲のサイズはスクロール方向における対象とスクロールポートの寸法の合計です。これまでのすべての例で、アニメーション添付範囲の高さはコンテナーの高さとアニメーション要素の高さの合計です。

名前付きタイムライン範囲 `cover` がデフォルトの範囲です。同じ結果を得るには、明示的に `<timeline-range-name>` を設定することもできます。

```css
.animated_element {
  animation-range-start: cover;
  animation-range-end: cover;
}
```

```html hidden live-sample___svg_cover
<div>
  <svg viewBox="-1 -1 462 1252" xmlns="http://www.w3.org/2000/svg">
    <rect class="small end" width="100" height="50" x="10" y="450" />
    <rect class="medium end" width="100" height="250" x="125" y="250" />
    <rect class="large end" width="100" height="500" x="240" y="0" />
    <rect class="container" width="350" height="250" x="0" y="500" />
    <rect class="small start" width="100" height="50" x="10" y="750" />
    <rect class="medium start" width="100" height="250" x="125" y="750" />
    <rect class="large start" width="100" height="500" x="240" y="750" />
    <text y="625" x="5">cover</text>
    <text y="520" x="360">100%</text>
    <line x1="0" x2="350" y1="500" y2="500" />
    <line x1="0" x2="350" y1="750" y2="750" />
    <text y="760" x="360">0%</text>
  </svg>
</div>
```

{{EmbedLiveSample("svg_cover", "100%", "720")}}

この画像はアニメーションタイムラインを示しています。アニメーション添付範囲の `0%` マークの先頭に要素が達した位置は黄色のブロックで示されています。これは `from` キーフレームが適用される時点の要素の位置を表します。赤いブロックは、`to` キーフレームが適用される時点でスクロールポートに対する対象要素の位置を表します。これはアニメーションの終了に達した時点でのアニメーション要素の位置です。

対象要素のサイズと選択したタイムライン範囲によって、先頭位置と末尾位置が重なる場合があります。重なった領域（後続の図に示す）は、赤と黄色の縞模様で表します。

### contain

名前付きタイムライン範囲 `contain` は、アニメーションをスクロールポート内に完全に収めます。完全に表示可能な場合、この範囲はアニメーション要素が 100% 表示された時に開始し、完全には表示されなくなった時に終了します。

`contain` 値は、対象要素がスクロールポートより小さい（スクロールポートに完全に収まる）場合または大きい場合に応じて、主ボックスがスクロールポート内のビュー進行可視性範囲に完全に収まるか、完全に覆うかの範囲を表します。

- 要素がスクロール方向でスクロールポートより小さい場合、アニメーション要素の末尾境界端がスクロールポートの末尾端と揃った時に `0%` となり、アニメーション要素の先頭境界端がスクロールポートの先頭端と揃った時に `100%` になります。つまり、`contain` 値は、対象要素がスクロールポートに最初に完全に収まった位置 (`0%`) から、スクロールポートに完全には収まらなくなった位置 (`100%`) までの範囲です。

- 要素がスクロールポートより大きい場合、アニメーション要素の先頭境界端がスクロールポートの先頭端に達した時に進行 `0%` となり、末尾境界端が末尾端と揃った時に `100%` になります。つまり、アニメーション要素がコンテナーより大きい場合、スクロールポート内に「収まらない」ため、アニメーション要素が完全に表示されることはありません。アニメーションは先頭端がスクロールポートの先頭端に達した時に開始し、アニメーション要素の末尾端がコンテナーの末尾端に達した時に終了します。

- アニメーション要素がコンテナーと同じサイズの場合、アニメーションは発生しますが、範囲は `0px` であり、ユーザーには見えません。

```css live-sample___contains
.animated_element {
  animation-range: contain;
}
```

```css hidden live-sample___contains
body::before {
  content: "Contain";
}
```

{{EmbedLiveSample("contains", "100%", "400")}}

この例では、アニメーション要素の元の高さはスクロールポートの高さの 20% であるため、スクロールポート内に完全に収めることができます。その結果、前述のとおり、要素がスクロールポートに入り始めると同時にアニメーションが開始し、スクロールポートから出始めると同時に終了するはずです。

`500px` のラジオボタンを選択すると、対象はスクロールポートの 2 倍の高さになります。アニメーション範囲は、対象要素がスクロールポートを初めて完全に覆った時に開始し、先頭端がコンテナーの先頭端に達した時に `0%` になります。要素がスクロールポートを完全には覆わなくなった時に終了し、末尾端がコンテナーの末尾端を通過した時に `100%` になります。

対象がスクロールコンテナーと同じサイズの場合、例えば `250px` を選択すると、アニメーションは発生しますが、範囲は `0px` です。`0%` と `100%` が同時に発生するため、アニメーションは瞬間的です。スタイルの違いが認識できるのは、`100%` キーフレーム状態で定義されたプロパティがアニメーション終了後に適用されるためです。これは、{{cssxref("animation-fill-mode")}} プロパティが `forwards` に設定されているためです。それ以外の場合、スクロールコンテナーと同じ高さの中間サイズの `250px` 対象は、アニメーションしていないように見えるでしょう。

```html hidden live-sample___svg_contain
<div>
  <svg viewBox="-1 -1 462 1000" xmlns="http://www.w3.org/2000/svg">
    <rect class="small end" width="100" height="50" x="10" y="500" />
    <rect class="medium end" width="100" height="250" x="120" y="500" />
    <rect class="large end" width="100" height="500" x="230" y="500" />
    <rect class="container" width="350" height="250" x="0" y="500" />
    <rect class="small start" width="100" height="50" x="10" y="700" />
    <rect class="medium start" width="100" height="250" x="120" y="500" />
    <rect class="large start" width="100" height="500" x="230" y="250" />
    <rect width="100" height="250" x="120" y="500" fill="url(#g)" />
    <rect width="100" height="250" x="230" y="500" fill="url(#g)" />
    <text y="460" x="10">contain</text>
    <text y="520" x="360">100%</text>
    <line x1="0" x2="350" y1="500" y2="500" />
    <line x1="0" x2="350" y1="750" y2="750" />
    <text y="760" x="360">0%</text>
  </svg>
</div>
```

```css hidden live-sample___svg_contain
body div,
body svg {
  margin: -60px 0 -300px;
}
```

{{EmbedLiveSample("svg_contain", "100%", "450")}}

アニメーションは、`50px` の例ではコンテナーの白い領域、`250px` と `500px` の例では赤／黄色の領域で要素がある範囲で発生します。

`cover` 値と `contain` 値を比較すると理解しやすい場合があります。一括指定の `animation-range` プロパティを使用して、`animation-range-start` プロパティと `animation-range-end` プロパティに同じ `<animation-name-range>` 値を設定できます。

```css live-sample___cover_contain
#A {
  animation-range: contain;
}
#B {
  animation-range: cover;
}
```

```css hidden live-sample___cover_contain
body::before {
  content: "contain と cover";
}
#A,
#B {
  width: 140px;
}
#A::after {
  content: " ( contain )";
}
#B::after {
  content: " ( cover ) ";
}
```

{{EmbedLiveSample("cover_contain", "100%", "420")}}

別のラジオボタンを選択してスクロールポートをスクロールし、アニメーションタイムラインに対する `cover` 値と `contain` 値の効果を比較してください。

他の `<timeline-range-name>` キーワード値も見てみましょう。

### entry と exit

対象がスクロールポートに入っているか出ているかの処理中だけアニメーション全体を発生させるには、それぞれ `entry` または `exit` 値を使用します。この 2 つの値では、アニメーション添付範囲はスクロールポートのサイズではなく、アニメーション要素のサイズに基づいて決まります。

#### entry

`entry` では、対象要素の先頭端がスクロールポートの末尾端を通過し、アニメーション要素がスクロールポートに入り始めた瞬間に進行 `0%` になります。

対象が表示領域に入る間にアニメーション全体が発生し、完全に表示された時、または先頭端に達した時の、いずれか先に発生した時点で終了します。アニメーション要素がスクロールポートより小さい場合、アニメーション添付範囲は対象のサイズになります。

{{EmbedLiveSample("svg_entry_only", "100%", "500")}}

進行 `0%` の位置は黄色で示されています。進行 `100%` の位置は赤色で示されています。アニメーション要素がスクロールポートより大きい場合、これら 2 つの位置は重なり、縞模様の背景で示されます。

`entry` では、アニメーション添付範囲はアニメーション要素のサイズとコンテナーのサイズのうち、小さい方になります。対象がスクロールポートより大きい場合、アニメーション添付範囲はスクロールポート全体になります。`entry` では、対象の末尾端がスクロールポートの末尾端を通過した時、またはアニメーション要素がスクロール方向でスクロールポートより大きい場合はアニメーション要素の先頭端がスクロールポートの先頭端に達した時に `100%` になります。

`animation-range-start: entry` の設定は、`animation-range-start: cover` の設定と同じです。
`animation-range-end: entry` の設定は、`animation-range-end: contain` の設定と同等です。

```html hidden live-sample___svg_entry_only
<div>
  <svg viewBox="-60 400 530 980" xmlns="http://www.w3.org/2000/svg">
    <rect class="small end" width="100" height="50" x="10" y="700" />
    <rect class="medium end" width="100" height="250" x="120" y="500" />
    <rect class="large end" width="100" height="500" x="230" y="500" />
    <rect class="container" width="350" height="250" x="0" y="500" />
    <rect class="small start" width="100" height="50" x="10" y="750" />
    <rect class="medium start" width="100" height="250" x="120" y="750" />
    <rect class="large start" width="100" height="500" x="230" y="750" />
    <rect width="100" height="250" x="230" y="750" fill="url(#g)" />
    <text y="460" x="10">entry</text>
    <text y="520" x="360">100%</text>
    <text y="690" x="-50">100%</text>
    <line x1="130" x2="350" y1="500" y2="500" />
    <line x1="-10" x2="120" y1="700" y2="700" />
    <line x1="0" x2="350" y1="750" y2="750" />
    <text y="760" x="360">0%</text>
  </svg>
</div>
```

#### exit

`exit` 値は `entry` の逆です。
`exit` では、アニメーション要素の先頭端がスクロールポートの先頭端を通過した時に添付範囲が開始します。

```html hidden live-sample___svg_exit_only
<div>
  <svg viewBox="-60 -1 530 800" xmlns="http://www.w3.org/2000/svg">
    <rect class="small end" width="100" height="50" x="10" y="450" />
    <rect class="medium end" width="100" height="250" x="120" y="250" />
    <rect class="large end" width="100" height="500" x="230" y="0" />
    <rect class="container" width="350" height="250" x="0" y="500" />
    <rect class="small start" width="100" height="50" x="10" y="501" />
    <rect class="medium start" width="100" height="250" x="120" y="500" />
    <rect class="large start" width="100" height="500" x="230" y="250" />
    <rect width="100" height="250" x="230" y="250" fill="url(#g)" />
    <text y="600" x="10">exit</text>
    <text y="520" x="370">100%</text>
    <line x1="-5" x2="365" y1="500" y2="500" />
    <line x1="-10" x2="140" y1="550" y2="550" />
    <line x1="110" x2="360" y1="750" y2="750" />
    <text y="760" x="370">0%</text>
    <text y="560" x="-60">0%</text>
  </svg>
</div>
```

```css hidden live-sample___svg_entry_only live-sample___svg_exit_only
:root body div {
  margin: 0 0 -140px 0;
}
```

{{EmbedLiveSample("svg_exit_only", "100%", "460")}}

対象の先頭端がスクロールポートの先頭端に達した時に進行 `0%` になります。
対象の末尾端が先頭端を通過した時に進行 `100%` になります。
`animation-range-start: exit 0%` の設定は、`animation-range-start: contain 100%` の設定と同等です。
`animation-range-end: exit 100%` の設定は、`animation-range-end: cover 100%` と同等です。

#### entry と exit の比較

`entry` と `exit` を並べて見ると、対象のサイズがアニメーション添付範囲に与える影響を理解しやすくなります。この 2 つの値では、アニメーション添付範囲がコンテナーより大きくなることはありません。

```css live-sample___entry_exit
#A {
  animation-range: entry;
}
#B {
  animation-range: exit;
}
```

```css hidden live-sample___entry_exit
body::before {
  content: "entry と exit";
}
#A,
#B {
  width: 140px;
}
#A::after {
  content: " ( entry )";
}
#B::after {
  content: " ( exit ) ";
}
```

表示ボックスをスクロールして `entry` 値と `exit` 値の範囲を確認し、ラジオボタンを使用して対象のサイズを変更してから、再度スクロールしてください。

{{EmbedLiveSample("entry_exit", "100%", "400")}}

対象がスクロールポート内に完全に収まるほど十分に小さい場合、アニメーション添付タイムラインはスクロールポートの先頭 (`entry`) または末尾 (`exit`) にあり、添付範囲のサイズはスクロール方向におけるアニメーション要素のサイズに制限されます。

`entry` と `exit` では、要素自体はスクロールポート内に収まらなくても、アニメーション範囲はスクロールポートのサイズに収められます。

対象要素がスクロールポートと同じサイズまたはそれ以上の場合、次のようになります。

- `entry` の場合、要素がスクロール方向でスクロールポートを完全に覆った時にアニメーションが終了します。
- `exit` の場合、要素がスクロール方向でスクロールポートを完全に覆うまでアニメーションは開始しません。

これは望みの効果ではない場合があります。要素全体がスクロールポートの先頭端への進入を完了するまで entry アニメーションを継続させたい場合、または要素がスクロールポートの末尾端から出始めると同時に exit アニメーションを開始させたい場合は、`entry-crossing` と `exit-crossing` を使用する必要があります。

### entry-crossing と exit-crossing

対象要素がスクロールポートより小さく、スクロールポートへの進入または退出時にアニメーション全体を発生させたい場合は、それぞれ [`entry`](#entry) または [`exit`](#exit) を使用できます。

対象がスクロールポートより大きい場合、要素がスクロールポートに進入または退出する全過程でアニメーションは実行されません。`entry` 値では、要素がスクロールポートに完全に進入する前に、要素の先頭端がスクロールポートの先頭端に達した時を進行 `100%` に設定します。`exit` では、対象の一部が既にスクロールポートから退出した時点で、要素の末尾端がスクロールコンテナーの末尾端に達した時に進行 `0%` になります。この 2 つの値では、アニメーション添付範囲は対象より小さくなります。この効果が望みでない場合は、`*-crossing` 値が解決策になるかもしれません。

#### entry-crossing

`entry-crossing` 値は、アニメーション要素がスクロールポートの末尾端を通過する範囲を表します。要素の先頭端がスクロールポートの末尾端と揃った時に進行 `0%` となり、要素の末尾端がスクロールポートの末尾端に達した時、つまりスクロールポート内へのスクロールが完全に終了した時に進行 `100%` になります。

{{EmbedLiveSample("svg_entry-crossing", "100%", "600")}}

ライブ例で 2 つの値を比較すると理解しやすい場合があります。

```css live-sample___entry_crossing
#A {
  animation-range: entry;
}
#B {
  animation-range: entry-crossing;
}
```

```css hidden live-sample___entry_crossing
body::before {
  content: "entry と entry-crossing";
}
#A::after {
  content: " ( entry )";
}
#B::after {
  content: " ( entry-crossing ) ";
}
```

さまざまな高さの値を選択し、スクロールしてサイズごとに `entry` と `entry-crossing` を比較してください。

{{EmbedLiveSample("entry_crossing", "100%", "400")}}

`500px` を選択してアニメーション要素がコンテナーより高い場合を除き、効果が似ていることを確認してください。
`entry-crossing` 範囲は、要素がスクロールポートと同じサイズまたはそれ以下の場合は `entry` と同じ結果になります。しかし、要素がスクロールポートより大きい場合、`100%` は遅れて発生し、末尾端がビューポート内に入った時だけ発生します。
アニメーション添付範囲は対象のサイズであり、スクロールポートのサイズに制限されません。

```html hidden live-sample___svg_entry-crossing
<div>
  <svg viewBox="-60 -1 530 1252" xmlns="http://www.w3.org/2000/svg">
    <rect class="small end" width="100" height="50" x="10" y="700" />
    <rect class="medium end" width="100" height="250" x="120" y="500" />
    <rect class="large end" width="100" height="500" x="230" y="500" />
    <rect class="container" width="350" height="250" x="0" y="500" />
    <rect class="small start" width="100" height="50" x="10" y="750" />
    <rect class="medium start" width="100" height="250" x="120" y="750" />
    <rect class="large start" width="100" height="500" x="230" y="750" />
    <rect
      class="orange"
      width="100"
      height="250"
      x="230"
      y="750"
      fill="url(#g)" />
    <text y="460" x="10">entry</text>
    <text y="520" x="360">100%</text>
    <text y="690" x="-50">100%</text>
    <line x1="130" x2="350" y1="500" y2="500" />
    <line x1="-10" x2="120" y1="700" y2="700" />
    <line x1="0" x2="350" y1="750" y2="750" />
    <text y="760" x="360">0%</text>
  </svg>

  <svg viewBox="-60 -1 530 1252" xmlns="http://www.w3.org/2000/svg">
    <rect class="small end" width="100" height="50" x="10" y="700" />
    <rect class="medium end" width="100" height="250" x="120" y="500" />
    <rect class="large end" width="100" height="500" x="230" y="250" />
    <rect class="container" width="350" height="250" x="0" y="500" />
    <rect class="small start" width="100" height="50" x="10" y="750" />
    <rect class="medium start" width="100" height="250" x="120" y="750" />
    <rect class="large start" width="100" height="500" x="230" y="750" />
    <text y="200" x="0">entry-crossing</text>
    <text y="260" x="330">100%</text>
    <text y="490" x="80">100%</text>
    <text y="690" x="-50">100%</text>
    <line x1="225" x2="345" y1="250" y2="250" />
    <line x1="0" x2="230" y1="500" y2="500" />
    <line x1="-10" x2="120" y1="700" y2="700" />
    <line x1="0" x2="350" y1="750" y2="750" />
    <text y="760" x="360">0%</text>
  </svg>
</div>
```

```css hidden hidden live-sample___svg_entry-crossing
:root body div {
  margin: -70px 0 -100px;
}
```

#### exit-crossing

`exit-crossing` 値は、アニメーション要素がスクロールポートの先頭端を通過する範囲を表します。要素の先頭端がスクロールポートの先頭端と揃った時に進行 `0%` となり、要素の末尾端がスクロールポートの先頭端に達した時に進行 `100%` になります。

{{EmbedLiveSample("svg_exit_crossing", "100%", "540")}}

`exit-crossing` では、対象がスクロールポートを覆うとすぐにアニメーションが開始します（`exit` では、対象の末尾端が表示領域に入るまでアニメーションは開始しません）。どちらの場合も、対象がスクロールポートの先頭端から完全に退出するまでアニメーションは継続します。

```css live-sample___exit_crossing
#A {
  animation-range: exit;
}
#B {
  animation-range: exit-crossing;
}
```

```css hidden live-sample___exit_crossing
body::before {
  content: "exit と exit-crossing";
}
#A::after {
  content: " ( exit )";
}
#B::after {
  content: " ( exit-crossing ) ";
}
```

`exit-crossing` は、要素がスクロールポートと同じサイズまたはそれ以下の場合は `exit` と同じ結果になります。しかし、要素がスクロールポートより大きい場合、要素の末尾端がスクロールポート内に入るまで待つのではなく、要素の先頭端がスクロールポートの先頭端に達するとすぐに `0%` が発生します。

{{EmbedLiveSample("exit_crossing", "100%", "400")}}

`entry-crossing` と同様に、アニメーション添付範囲は対象のサイズであり、スクロールポートのサイズに制限されません。

```html hidden live-sample___svg_exit_crossing
<div>
  <svg viewBox="-60 -1 530 1052" xmlns="http://www.w3.org/2000/svg">
    <rect class="small end" width="100" height="50" x="10" y="450" />
    <rect class="medium end" width="100" height="250" x="120" y="250" />
    <rect class="large end" width="100" height="500" x="230" y="0" />
    <rect class="container" width="350" height="250" x="0" y="500" />
    <rect class="small start" width="100" height="50" x="10" y="501" />
    <rect class="medium start" width="100" height="250" x="120" y="500" />
    <rect class="large start" width="100" height="500" x="230" y="250" />
    <rect width="100" height="250" x="230" y="250" fill="url(#g)" />
    <text y="800" x="-10">exit</text>
    <text y="520" x="370">100%</text>
    <line x1="-5" x2="365" y1="500" y2="500" />
    <line x1="-10" x2="140" y1="550" y2="550" />
    <line x1="110" x2="360" y1="750" y2="750" />
    <text y="760" x="370">0%</text>
    <text y="560" x="-60">0%</text>
  </svg>
  <svg viewBox="-60 -1 530 1052" xmlns="http://www.w3.org/2000/svg">
    <rect class="small end" width="100" height="50" x="10" y="450" />
    <rect class="medium end" width="100" height="250" x="120" y="250" />
    <rect class="large end" width="100" height="500" x="230" y="0" />
    <rect class="container" width="350" height="250" x="0" y="500" />
    <rect class="small start" width="100" height="50" x="10" y="501" />
    <rect class="medium start" width="100" height="250" x="120" y="500" />
    <rect class="large start" width="100" height="500" x="230" y="500" />
    <text y="800" x="-10">exit-crossing</text>
    <text y="520" x="370">100%</text>
    <line x1="-5" x2="365" y1="500" y2="500" />
    <line x1="-10" x2="140" y1="550" y2="550" />
    <line x1="110" x2="360" y1="750" y2="750" />
    <text y="760" x="370">0%</text>
    <text y="560" x="-60">0%</text>
  </svg>
</div>
```

```css hidden hidden live-sample___svg_exit_crossing
:root body div {
  margin-bottom: -300px;
}
```

```html hidden live-sample___svg_exit_crossing live-sample___svg_entry_only live-sample___svg_exit_only live-sample___svg_contain live-sample___svg_cover live-sample___svg_entry-crossing
<svg id="gradient">
  <defs>
    <linearGradient
      id="g"
      x1="0"
      y1="0"
      x2="20"
      y2="20"
      spreadMethod="repeat"
      gradientUnits="userSpaceOnUse">
      <stop offset="50%" stop-color="red" />
      <stop offset="50%" stop-color="yellow" />
    </linearGradient>
  </defs>
</svg>
```

```css hidden live-sample___svg_exit_crossing live-sample___svg_entry_only live-sample___svg_exit_only live-sample___svg_contain live-sample___svg_cover live-sample___svg_entry-crossing
body::before {
  display: block;
  text-align: center;
  font-family: sans-serif;
  font-size: 1.5rem;
}
div {
  display: flex;
  gap: 20px;
}
svg {
  width: 260px;
}
#gradient {
  height: 1px;
  position: absolute;
  width: 1px;
}
rect {
  stroke: black;
  stroke-width: 3;
}
.start {
  fill: yellow;
}
.end {
  fill: red;
}
.container {
  fill: none;
}
text {
  font: 40px monospace;
  fill: black;
}
line {
  stroke: black;
  stroke-width: 8;
  stroke-dasharray: 10;
}
```

### その他の進行値

このガイドでは、進行の `0%` 点と `100%` 点について説明しました。animation-range 値は、これらの進行点だけに限定されません。名前付きアニメーション範囲はいずれも、指定量またはアニメーション添付範囲全体のパーセントで内側にずらすことができます。これは[インセット](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timeline_insets)ガイドで説明しています。

## 関連情報

- {{cssxref("timeline-range-name")}} データ型
- [キーフレームセレクター](/ja/docs/Web/CSS/Reference/Selectors/Keyframe_selectors)
- [スクロール駆動アニメーションタイムライン](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines)
- [タイムラインインセットを理解する](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timeline_insets)
- [スクロール駆動アニメーション](/ja/docs/Web/CSS/Guides/Scroll-driven_animations)モジュール
- [CSS アニメーション](/ja/docs/Web/CSS/Guides/Animations)モジュール
- [ウェブアニメーション API](/ja/docs/Web/API/Web_Animations_API)

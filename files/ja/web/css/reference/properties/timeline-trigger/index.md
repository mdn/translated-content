---
title: "`timeline-trigger` プロパティ"
short-title: timeline-trigger
slug: Web/CSS/Reference/Properties/timeline-trigger
l10n:
  sourceCommit: 1a2a5b56a689b441ebf3be91b90f15746c5a5a01
---

{{SeeCompatTable}}

**`timeline-trigger`** は [CSS](/ja/docs/Web/CSS) の[一括指定プロパティ](/ja/docs/Web/CSS/Guides/Cascade/Shorthand_properties)で、要素に[スクロール駆動アニメーション](/ja/docs/Web/CSS/Guides/Animation_triggers/Using_scroll-triggered_animations)のトリガーを定義します。

## 構成要素のプロパティ

このプロパティは、以下の CSS プロパティの一括指定です。

- {{cssxref("timeline-trigger-name")}}
- {{cssxref("timeline-trigger-source")}}
- {{cssxref("timeline-trigger-activation-range")}}
- {{cssxref("timeline-trigger-active-range")}}

## 構文

```css
/* キーワード */
timeline-trigger: none;

/* 名前 | ソース */
timeline-trigger: --t view();
timeline-trigger: --t --my-timeline;

/* 名前 | ソース | 有効化範囲 */
timeline-trigger: --t view() contain;
timeline-trigger: --t --my-timeline entry exit 50%;

/* 名前 | ソース | 有効化範囲 | 作動範囲 */
timeline-trigger: --t view() contain / cover;
timeline-trigger: --t --my-timeline entry / entry exit 50%;

/* 複数のトリガー */
timeline-trigger:
  --t view(),
  --other-trigger --my-timeline entry / entry 50% exit 50%;

/* グローバル値 */
timeline-trigger: inherit;
timeline-trigger: initial;
timeline-trigger: revert;
timeline-trigger: revert-layer;
timeline-trigger: unset;
```

### 値

このプロパティは、キーワード `none` またはカンマ区切りの `<timeline-trigger>` の値のリストとして指定します。

- `none`
  - : 要素がトリガーを作成しないことを指定し、4 つすべての個別指定プロパティをデフォルト値にリセットします。
- `<timeline-trigger>`
  - : 次の値をスペースで区切ったリストとして指定します。
    - `<'timeline-trigger-name'>`
      - : トリガーの識別名を表す {{cssxref("timeline-trigger-name")}} の値を指定します。デフォルトは `none` です。
    - `<'timeline-trigger-source'>`
      - : トリガーのタイムラインを表す {{cssxref("timeline-trigger-source")}} の値を指定します。デフォルトは `auto` です。
    - `<'timeline-trigger-activation-range'>` {{optional_inline}}
      - : トリガーの有効化範囲を表す {{cssxref("timeline-trigger-activation-range")}} の値を指定します。デフォルトは `normal` で、[ビュー進行タイムライン](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines#view_progress_timelines)の {{cssxref("timeline-trigger-source")}} では `cover 0% cover 100%` と、[スクロール進行タイムライン](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines#scroll_progress_timelines)の `timeline-trigger-source` では `0% 100%` と同等です。
    - `<'timeline-trigger-active-range'>` {{optional_inline}}
      - : スラッシュ (`/`) に続けて、トリガーの作動範囲を表す {{cssxref("timeline-trigger-active-range")}} の値を指定します。デフォルトは `auto` で、`<'timeline-trigger-active-range'>` を `<'timeline-trigger-activation-range'>` と同じ値に設定します。

## 解説

`timeline-trigger` プロパティは、[CSS スクロール駆動アニメーション](/ja/docs/Web/CSS/Guides/Animation_triggers/Using_scroll-triggered_animations)のトリガーを作成するために使用するすべての個別指定プロパティを、一つの宣言で設定できます。カンマ区切りの `timeline-trigger` 値のリスト内で指定されなかった構成要素のプロパティは、デフォルト値に設定されます。

### 一括指定プロパティの順序

一部の構成要素のプロパティは値の型が共通しているため、一括指定内でのこれらの構成要素のプロパティの順序が重要です。値は指定された順序で指定する必要があります。

- {{cssxref("timeline-trigger-name")}}
- {{cssxref("timeline-trigger-source")}}
- {{cssxref("timeline-trigger-activation-range")}}
- スラッシュに続く {{cssxref("timeline-trigger-active-range")}}

`timeline-trigger-active-range` の値は、{{cssxref("timeline-trigger-activation-range")}} の値が含まれている場合にのみ指定できます。2 つの値はスラッシュ (`/`) で区切ります。

例えば、次のようになります。

```css
.trigger {
  timeline-trigger: --my-trigger view() entry / contain;
}
```

この宣言を設定した要素は、次の状態になります。

- {{cssxref("timeline-trigger-name")}} が `--my-trigger` の識別名になります。
- {{cssxref("timeline-trigger-source")}} の値が [`view()`](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines#anonymous_view_progress_timeline_the_view_function) になり、要素の最も近い祖先スクロール要素を選択してタイムライントリガーを定義します。
- 有効化範囲が `entry` になり、追跡対象の要素が [`entry`](/ja/docs/Web/CSS/Reference/Values/timeline-range-name#entry) 範囲に入るとトリガーが有効化されます。これは、要素の先頭の辺がスクロールポートの末端の辺を越えてから要素の末尾の辺がスクロールポートの末端の辺を越えるまでの範囲です。
- 作動範囲が `contain` になり、一度有効化されると、追跡対象の要素が [`contain`](/ja/docs/Web/CSS/Reference/Values/timeline-range-name#contain) 範囲から出るまでトリガーが作動状態を維持します。この範囲では、追跡対象の要素の一部がスクロールポート内に表示されています。

前述のトリガーでアニメーション対象要素をトリガーするには、アニメーション対象要素の {{cssxref("animation-trigger")}} プロパティで `timeline-trigger-name` を参照します。アニメーション対象要素自身でトリガーを作成できるようにするには、`timeline-trigger` プロパティと `animation-trigger` プロパティの両方を設定します。

### `none` 値

`none` キーワードは、要素がスクロール駆動アニメーションのトリガーを作成しないことを指定します。`none` を設定することは、`none auto normal / normal` を設定することと同等で、対応する 4 つの個別指定プロパティをすべてデフォルト値にリセットします。

## 公式定義

{{cssinfo}}

## 形式文法

{{csssyntax}}

## 例

### 基本的な使い方

この例では、`timeline-trigger` 一括指定プロパティを使用してスクロール駆動アニメーションを作成する方法を示します。

#### HTML

マークアップには、アニメーションを適用する要素とトリガーを作成する要素の 2 つの {{htmlelement("div")}} 要素があります。簡略化のため、ページをスクロールさせる基本的なテキストコンテンツは非表示にしています。

```html
<div class="animated">アニメーションします</div>

...

<div class="trigger">トリガーを作成します</div>

...
```

```html hidden live-sample___basic-example live-sample___multiple-values
<div class="animated">アニメーションします</div>

<p>
  Fusce dictum ex quis ipsum consectetur placerat. Cras sed lectus ex. Quisque
  purus dolor, vulputate ac mi eget, commodo varius odio. Suspendisse faucibus
  ipsum vel libero finibus, in placerat nibh congue. Sed iaculis, metus et
  euismod posuere, mi diam vestibulum felis, ac vulputate eros ipsum id justo.
  Etiam a tincidunt purus. Maecenas semper sed enim at blandit. Aenean ut
  sagittis lorem, eget gravida purus. Phasellus eleifend, lectus nec pulvinar
  facilisis, dui dolor feugiat odio, iaculis tempor felis est non tortor. In
  suscipit lorem efficitur molestie tempus. Integer sit amet neque et risus
  iaculis sodales sed eget diam. Quisque sodales nunc sapien, vitae lacinia ex
  luctus quis. Maecenas scelerisque scelerisque elit eu consequat. Etiam ac
  tristique tellus, sed tincidunt velit.
</p>

<p>
  Fusce dictum ex quis ipsum consectetur placerat. Cras sed lectus ex. Quisque
  purus dolor, vulputate ac mi eget, commodo varius odio. Suspendisse faucibus
  ipsum vel libero finibus, in placerat nibh congue. Sed iaculis, metus et
  euismod posuere, mi diam vestibulum felis, ac vulputate eros ipsum id justo.
  Etiam a tincidunt purus. Maecenas semper sed enim at blandit. Aenean ut
  sagittis lorem, eget gravida purus. Phasellus eleifend, lectus nec pulvinar
  facilisis, dui dolor feugiat odio, iaculis tempor felis est non tortor. In
  suscipit lorem efficitur molestie tempus. Integer sit amet neque et risus
  iaculis sodales sed eget diam. Quisque sodales nunc sapien, vitae lacinia ex
  luctus quis. Maecenas scelerisque scelerisque elit eu consequat. Etiam ac
  tristique tellus, sed tincidunt velit.
</p>

<div class="trigger">トリガーを作成します</div>

<p>
  Fusce dictum ex quis ipsum consectetur placerat. Cras sed lectus ex. Quisque
  purus dolor, vulputate ac mi eget, commodo varius odio. Suspendisse faucibus
  ipsum vel libero finibus, in placerat nibh congue. Sed iaculis, metus et
  euismod posuere, mi diam vestibulum felis, ac vulputate eros ipsum id justo.
  Etiam a tincidunt purus. Maecenas semper sed enim at blandit. Aenean ut
  sagittis lorem, eget gravida purus. Phasellus eleifend, lectus nec pulvinar
  facilisis, dui dolor feugiat odio, iaculis tempor felis est non tortor. In
  suscipit lorem efficitur molestie tempus. Integer sit amet neque et risus
  iaculis sodales sed eget diam. Quisque sodales nunc sapien, vitae lacinia ex
  luctus quis. Maecenas scelerisque scelerisque elit eu consequat. Etiam ac
  tristique tellus, sed tincidunt velit.
</p>

<p>
  Fusce dictum ex quis ipsum consectetur placerat. Cras sed lectus ex. Quisque
  purus dolor, vulputate ac mi eget, commodo varius odio. Suspendisse faucibus
  ipsum vel libero finibus, in placerat nibh congue. Sed iaculis, metus et
  euismod posuere, mi diam vestibulum felis, ac vulputate eros ipsum id justo.
  Etiam a tincidunt purus. Maecenas semper sed enim at blandit. Aenean ut
  sagittis lorem, eget gravida purus. Phasellus eleifend, lectus nec pulvinar
  facilisis, dui dolor feugiat odio, iaculis tempor felis est non tortor. In
  suscipit lorem efficitur molestie tempus. Integer sit amet neque et risus
  iaculis sodales sed eget diam. Quisque sodales nunc sapien, vitae lacinia ex
  luctus quis. Maecenas scelerisque scelerisque elit eu consequat. Etiam ac
  tristique tellus, sed tincidunt velit.
</p>
```

#### CSS

`.animated` 要素の {{cssxref("position")}} を `fixed` に設定し、スクロールポートの左上近くに配置して、アニメーションの開始時と停止時が確認できるようにします。

```css hidden live-sample___basic-example
body {
  width: 80%;
  margin: 0 auto;
  font-family: "Helvetica", "Arial";
  font-size: 1.3rem;
}

div {
  height: 100px;
  border: 5px solid black;
}

.animated {
  width: 100px;
  background: orange;
}

.trigger {
  background: wheat;
}
```

```css live-sample___basic-example
.animated {
  position: fixed;
  top: 25px;
  left: 25px;
}
```

次に、`rotate` アニメーションを作成する {{cssxref("@keyframes")}} を定義します。

```css live-sample___basic-example
@keyframes rotate {
  from {
    rotate: 0deg;
  }

  to {
    rotate: 360deg;
  }
}
```

{{cssxref("animation")}} 一括指定を使用して、`rotate` アニメーションを `.animated` 要素に適用します。トリガーがない場合、アニメーションはページの読み込み時に開始します。`--t` の `timeline-trigger-name` を参照し、`<animation-action>` の値として `play` と `pause` を指定する {{cssxref("animation-trigger")}} プロパティを含めます。これにより、有効化時にアニメーションが再生され、無効化時に一時停止します。

```css live-sample___basic-example
.animated {
  animation: rotate 3s infinite linear;
  animation-trigger: --t play pause;
}
```

`.trigger` 要素は、`timeline-trigger` を `--t view() entry / cover` に設定して `.animated` 要素のトリガーを作成します。この設定は、すべてを一つの宣言で次のように指定します。

- {{cssxref("timeline-trigger-name")}} を `--t` に設定します。これは `.animated` 要素の `animation-trigger` プロパティ値で参照されている識別子と一致し、2 つを関連付けます。
- {{cssxref("timeline-trigger-source")}} を [`view()`](/ja/docs/Web/CSS/Reference/Properties/animation-timeline/view) に設定します。これによりタイムライントリガーはビュー進行タイムラインに設定され、タイムライントリガーを提供する要素は最も近いスクロール祖先要素になります。
- {{cssxref("timeline-trigger-activation-range")}} を [`entry`](/ja/docs/Web/CSS/Reference/Values/timeline-range-name#entry) に設定します。これは、追跡対象の要素のブロック先頭の辺がスクロールポートに入るとトリガーが有効化されることを意味します。
- {{cssxref("timeline-trigger-active-range")}} を [`cover`](/ja/docs/Web/CSS/Reference/Values/timeline-range-name#cover) に設定します。これは、一度有効化されると、追跡対象の要素がスクロールポートを完全に出るまでトリガーが作動状態を維持することを意味します。

```css live-sample___basic-example
.trigger {
  timeline-trigger: --t view() entry / cover;
}
```

#### 結果

{{EmbedLiveSample("basic-example", "100%", "240")}}

コンテンツをスクロールしてみてください。追跡対象の要素が `entry` 範囲に入ると回転が開始します。つまり、`.trigger` 要素がスクロールポートの下端に最初に入ったときです。アニメーションは `.trigger` 要素がスクロールポートから完全に出るまで停止しません。

### 複数の timeline-trigger 値

この例は前の例を発展させ、同じ要素に複数の `timeline-trigger` の値を設定して、複数のアニメーションをトリガーする複数のトリガーを作成する方法を示します。

#### HTML

マークアップは前の例と似ていますが、クラスが `animated2` のアニメーション対象 `<div>` 要素が追加されています。この例には、アニメーション対象要素が 2 つとトリガーを作成する要素が 1 つあります。

```html hidden live-sample___basic-example live-sample___multiple-values
<div class="animated2">これもアニメーションします</div>
```

#### CSS

前の例と同様にアニメーション対象要素の `position` を `fixed` にし、重ならないように異なる `left` の値を設定します。

```css hidden live-sample___multiple-values
body {
  width: 80%;
  margin: 0 auto;
  font-family: "Helvetica", "Arial";
  font-size: 1.3rem;
}

div {
  height: 100px;
  border: 5px solid black;
}

.animated,
.animated2 {
  width: 100px;
  background: orange;
}

.trigger {
  background: wheat;
}
```

```css live-sample___multiple-values
.animated,
.animated2 {
  position: fixed;
  top: 25px;
}

.animated {
  left: 25px;
}

.animated2 {
  left: 150px;
}
```

アニメーションの `@keyframes` を 2 組定義します。

```css live-sample___multiple-values
@keyframes rotate {
  from {
    rotate: 0deg;
  }

  to {
    rotate: 360deg;
  }
}

@keyframes up-down {
  0% {
    translate: 0 0;
  }

  25% {
    translate: 0 25px;
  }

  50% {
    translate: 0 0;
  }

  75% {
    translate: 0 -25px;
  }

  100% {
    translate: 0 0;
  }
}
```

アニメーション対象要素にはそれぞれ異なるアニメーション設定があり、別々のタイムライントリガーと異なる `<animation-action>` の値によってトリガーされます。前の例と同じ `animation` を `.animated` 要素に適用し、異なる `animation` を `.animated2` 要素に適用します。どちらにも `animation-trigger` プロパティを適用しますが、値は異なります。最初のアニメーションは有効化時に再生され、無効化時に逆再生されます。一方、2 番目は有効化時に再生され、無効化時に一時停止します。

```css live-sample___multiple-values
.animated {
  animation: rotate 3s infinite linear both;
  animation-trigger: --t play-forwards play-backwards;
}

.animated2 {
  animation: up-down 1s infinite linear;
  animation-trigger: --t2 play pause;
}
```

`.trigger` に 2 つの値を含む `timeline-trigger` の値を設定します。それぞれの値には異なる `timeline-trigger-name`、`timeline-trigger-activation-range`、`timeline-trigger-active-range` の値が含まれます。その結果、アニメーション対象要素は異なるオフセットでアニメーションの開始と停止を行います。

```css live-sample___multiple-values
.trigger {
  timeline-trigger:
    --t view() entry / cover,
    --t2 view() contain;
}
```

```css hidden live-sample___basic-example live-sample___multiple-values
@supports not (timeline-trigger: --t view() entry / cover) {
  body::before {
    content: "このブラウザーは timeline-trigger プロパティに対応していません";
    background-color: wheat;
    text-align: center;
    padding: 1rem 0;

    z-index: 1;
    position: fixed;
    inset: 40% 0 auto;
  }
}
```

#### 結果

{{EmbedLiveSample("multiple-values", "100%", "240")}}

コンテンツをスクロールしてみてください。最初のアニメーション対象要素は、スクロールポートの下端付近で追跡対象の要素が `entry` 範囲に入ると回転を開始し、追跡対象の要素がスクロールポートから完全に出ると逆回転します。2 番目のアニメーション対象要素は、追跡対象の要素がスクロールポート内に完全に入ると上下に動き始め、追跡対象の要素がスクロールポートから出始めると停止します。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{cssxref("animation-trigger")}}
- {{cssxref("timeline-trigger-name")}}、{{cssxref("timeline-trigger-source")}}、{{cssxref("timeline-trigger-activation-range")}}、{{cssxref("timeline-trigger-active-range")}}
- {{cssxref("trigger-scope")}}
- {{cssxref("animation-action")}} 型
- [CSS スクロール駆動アニメーションの使用](/ja/docs/Web/CSS/Guides/Animation_triggers/Using_scroll-triggered_animations)
- [CSS アニメーショントリガー](/ja/docs/Web/CSS/Guides/Animation_triggers)モジュール
- [CSS アニメーション](/ja/docs/Web/CSS/Guides/Animations)モジュール

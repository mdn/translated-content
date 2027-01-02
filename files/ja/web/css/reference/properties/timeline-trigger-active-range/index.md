---
title: "`timeline-trigger-active-range` プロパティ"
short-title: timeline-trigger-active-range
slug: Web/CSS/Reference/Properties/timeline-trigger-active-range
l10n:
  sourceCommit: 1a2a5b56a689b441ebf3be91b90f15746c5a5a01
---

{{SeeCompatTable}}

**`timeline-trigger-active-range`** は [CSS](/ja/docs/Web/CSS) の[一括指定プロパティ](/ja/docs/Web/CSS/Guides/Cascade/Shorthand_properties)で、[スクロール駆動アニメーション](/ja/docs/Web/CSS/Guides/Animation_triggers/Using_scroll-triggered_animations)のトリガーの作動範囲を指定します。

## 構成要素のプロパティ

このプロパティは、以下の CSS プロパティの一括指定です。

- {{cssxref("timeline-trigger-active-range-start")}}
- {{cssxref("timeline-trigger-active-range-end")}}

## 構文

```css
/* キーワード */
timeline-trigger-active-range: normal;
timeline-trigger-active-range: auto;

/* 範囲の先頭のみ */
/* オフセットのみ */
timeline-trigger-active-range: 10%;
timeline-trigger-active-range: 40px;
/* 名前付きタイムラインのみ */
timeline-trigger-active-range: cover;
/* 名前付きタイムラインとオフセット値 */
timeline-trigger-active-range: exit -10%;
timeline-trigger-active-range: contain 50px;

/* 範囲の先頭と末尾 */
timeline-trigger-active-range: entry exit;
/* 先頭のみオフセット */
timeline-trigger-active-range: 10% normal;
timeline-trigger-active-range: 100px contain;
timeline-trigger-active-range: entry 10% contain;
/* 末尾のみオフセット */
timeline-trigger-active-range: normal exit-crossing 90%;
timeline-trigger-active-range: auto 10%;
timeline-trigger-active-range: contain contain 90%;
/* 先頭と末尾の両方にオフセット */
timeline-trigger-active-range: 5% 95%;
timeline-trigger-active-range: 200px exit 600px;
timeline-trigger-active-range: entry 10% 90%;
/* 先頭と末尾の両方に名前付きタイムラインとオフセット */
timeline-trigger-active-range: entry 0% exit 50%;
timeline-trigger-active-range: contain 100px contain 90%;

/* 複数の範囲 */
timeline-trigger-active-range:
  cover,
  entry -5% exit 50%;

/* グローバル値 */
timeline-trigger-active-range: inherit;
timeline-trigger-active-range: initial;
timeline-trigger-active-range: revert;
timeline-trigger-active-range: revert-layer;
timeline-trigger-active-range: unset;
```

### 値

このプロパティは、カンマ区切りのアニメーション範囲のリストとして指定します。それぞれのアニメーション範囲は、{{cssxref("timeline-trigger-active-range-start")}} の値と、任意で {{cssxref("timeline-trigger-active-range-end")}} の値として指定します。

- `<'timeline-trigger-active-range-start'>`
  - : キーワード `normal`、キーワード `auto`、{{cssxref("length-percentage")}}、{{cssxref("timeline-range-name")}}、または `<timeline-range-name>` に続く `<length-percentage>`。{{cssxref("timeline-trigger-active-range-start")}} を表します。`<timeline-range-name>` のみを設定した場合、`<length-percentage>` はデフォルトで `0%` になります。
- `<'timeline-trigger-active-range-end'>`
  - : キーワード `normal`、キーワード `auto`、`<length-percentage>`、`<timeline-range-name>`、または `<timeline-range-name>` に続く `<length-percentage>`。{{cssxref("timeline-trigger-active-range-end")}} を表します。`<timeline-range-name>` のみを設定した場合、`<length-percentage>` はデフォルトで `100%` になります。

パーセント値は、名前付きタイムライン範囲が指定されている場合はその範囲の長さからの相対値で、指定されていない場合は `normal` が表すタイムラインからの相対値です。

## 解説

`timeline-trigger-active-range` プロパティは、トリガーの作動範囲の先頭、または先頭と末尾の両方を明示的に指定するために使用できます。このプロパティは、一つの宣言で {{cssxref("timeline-trigger-active-range-start")}} プロパティと {{cssxref("timeline-trigger-active-range-end")}} プロパティの両方を設定し、それぞれをタイムライン範囲、オフセット、またはその両方として指定します。先頭と末尾のオフセットは、どちらもそれぞれの範囲の先頭からの距離です。

トリガーの「作動範囲」は、関連付けられたスクロールポート上で、有効化された後に[CSS スクロール駆動アニメーション](/ja/docs/Web/CSS/Guides/Animation_triggers/Using_scroll-triggered_animations)のトリガーが作動状態を維持する範囲です。追跡対象の要素が「有効化範囲」に入ると有効化され、作動範囲から出ると無効化されます。デフォルト値は `auto` で、`timeline-trigger-active-range` の値を {{cssxref("timeline-trigger-activation-range")}} と同じに設定します。

作動範囲を有効化範囲より長くすると、小さな有効化範囲でアニメーションをトリガーしつつ、より広い範囲でトリガーを作動状態に維持できます。トリガーは、追跡対象の要素が作動範囲から出た場合にのみ無効化されます。

`normal` の値は、作動範囲をデフォルトの名前付き範囲に設定します。デフォルトの名前付き範囲は {{cssxref("timeline-trigger-source")}} によって異なり、[ビュー進行タイムライン](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines#view_progress_timelines)では `cover` と、[スクロール進行タイムライン](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines#scroll_progress_timelines)では `scroll` と同等です。デフォルトのオフセット値は `0%` と `100%` です。したがって、`normal` は `cover 0% cover 100%` または `scroll 0% scroll 100%` に解決されます。

`timeline-trigger-active-range` プロパティは、以下を設定するために使用できます。

- `normal` 範囲からの先頭と末尾のオフセット
  - : `<length>` または `<percentage>` の値は、`normal` タイムラインの先頭からのオフセットを指定します。繰り返しになりますが、ビュー進行タイムラインのソースではデフォルトで [`cover`](/ja/docs/Web/CSS/Reference/Values/timeline-range-name#cover) に、スクロール進行タイムラインのソースでは [`scroll`](/ja/docs/Web/CSS/Reference/Values/timeline-range-name#scroll) になります。負の値は先頭と末尾を外側にずらし、作動範囲を長くします。正の値は作動範囲の先頭と末尾を内側にずらし、範囲を短くします。
- 特定の名前付き範囲
  - : オフセットを含めずに `<timeline-range-name>` の値を設定した場合、先頭のオフセットはデフォルトで `0%`、末尾のオフセットは `100%` になります。名前付きタイムライン範囲には `cover`、`contain`、`entry`、`exit`、`entry-crossing`、`exit-crossing`、`scroll`があります。[タイムラインの範囲名について](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timeline_range_names)を参照してください。
- 特定の名前付き範囲からのオフセット
  - : `<timeline-range-name>` と `<length>` または `<percentage>` の値をどちらも指定した場合、先頭と末尾の値は指定された名前付き範囲に沿った距離だけずれます。パーセント値は指定された範囲からの相対値です。[パーセント値を使用したインセットの設定](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timeline_insets#setting_insets_using_percentages)を参照してください。

`timeline-trigger-active-range` 値の各構成要素では、`<timeline-range-name>` の値を `<length>` または `<percentage>` のオフセットより先に指定する必要があります。次の例では、`timeline-trigger-active-range-start` が `contain` に、`timeline-trigger-active-range-end` が `50%` に設定されているように見えるかもしれません。しかし実際は、`timeline-trigger-active-range-start` が `contain 50%` に設定され、`timeline-trigger-active-range-end` がデフォルトの `auto` になります。

```css
timeline-trigger-active-range: contain 50%;
```

`timeline-trigger-active-range-start` を `contain` に、`timeline-trigger-active-range-end` を `50%` に設定するには、デフォルトの開始オフセットである `0%` を明示的に指定します。

```css
timeline-trigger-active-range: contain 0% 50%;
```

設定する作動範囲は、有効化範囲と同じかそれより大きくする必要があります。具体的には、`timeline-trigger-active-range-start` の値は `timeline-trigger-activation-range-start` の値と同じ位置かそれより前に、`timeline-trigger-active-range-end` の値は `timeline-trigger-activation-range-end` の値と同じかそれより後に指定する必要があります。どちらかの値が有効化範囲内にある場合、その値は効果を持たず、作動範囲は有効化範囲と同じになります。

`timeline-trigger-active-range` プロパティは、{{cssxref("timeline-trigger-name")}}、{{cssxref("timeline-trigger-source")}}、{{cssxref("timeline-trigger-activation-range")}} プロパティとともに、一括指定の {{cssxref("timeline-trigger")}} プロパティで設定できます。

### `timeline-trigger-active-range` の明示値とデフォルト値

明示値とデフォルト値という点では、`timeline-trigger-active-range` は {{cssxref("animation-range")}} プロパティとまったく同じ方法で動作します。詳細は以下を参照してください。

- [2 つの値で範囲の先頭と末尾を明示的に定義する](/ja/docs/Web/CSS/Reference/Properties/animation-range#explicitly_defining_both_range_start_and_range_end_with_two_values)
- [範囲の先頭を定義して範囲の末尾をデフォルトにする](/ja/docs/Web/CSS/Reference/Properties/animation-range#defining_range_start_and_defaulting_range_end)

### 複数の範囲の指定

カンマ区切りの `timeline-trigger-active-range` 宣言で複数の値を指定すると、それぞれの値は {{cssxref("timeline-trigger-name")}} プロパティに名前が現れる順序で、各タイムライントリガーに適用されます。トリガーの数と `timeline-trigger-active-range` プロパティの値の数が一致しない場合は、[複数のアニメーションプロパティ値](/ja/docs/Web/CSS/Guides/Animations/Using#setting_multiple_animation_property_values)と同じ方法で適用されます。

- `timeline-trigger-active-range` の値の数が `timeline-trigger-name` の値の数を上回る場合、余分な範囲値は破棄されます。
- トリガー名の数が範囲の数より多い場合、すべての `timeline-trigger-name` の値に `timeline-trigger-active-range` の値が設定されるまで、値が循環的に使用されます。
- 複数の `timeline-trigger-name` の値が設定されていて、`timeline-trigger-active-range` の値が 1 つだけ設定されている場合、その `timeline-trigger-active-range` の値はすべての `timeline-trigger-name` に適用されます。

## 公式定義

{{cssinfo}}

## 形式文法

{{csssyntax}}

## 例

### 基本的な使い方

この例では、作動範囲が有効化範囲より長いトリガー付きアニメーションと、`timeline-trigger-active-range` プロパティが設定されていない同一のトリガー付きアニメーションを比較して、トリガーの作動範囲を延長した場合の効果を示します。

#### HTML

マークアップには、アニメーションを適用する要素 2 つとトリガーを作成する要素 2 つの計 4 つの {{htmlelement("div")}} 要素に加え、ページをスクロールさせるためのコンテンツがあります。簡略化のため、余分なコンテンツは非表示にしています。

```html
<div class="animated">アニメーションします</div>
<div class="animated longer">より長くアニメーション</div>

...
<section>
  <div class="trigger">トリガーを作成します</div>
  <div class="trigger longer">より長いトリガーを作成します</div>
</section>
...
```

```html hidden live-sample___basic-example
<div class="animated">アニメーションします</div>
<div class="animated longer">より長くアニメーション</div>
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

<section>
  <div class="trigger">トリガーを作成します</div>
  <div class="trigger longer">より長いトリガーを作成します</div>
</section>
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
.animated.longer {
  left: 150px;
}
section {
  display: flex;
  gap: 20px;
}
```

次に、`rotate` アニメーションの {{cssxref("@keyframes")}} を定義します。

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

{{cssxref("animation")}} 一括指定を使用して、`rotate` アニメーションを `.animated` 要素に適用します。関連付けられたトリガーがない場合、この要素はページの読み込み時にアニメーションを開始します。`animation-trigger` プロパティは、アニメーションをトリガーされたアニメーションにします。その値はそれぞれ `timeline-trigger-name` の `--t` と `--longer-t` を参照し、どちらも同じ `<animation-action>` の値である `play` と `pause` を定義します。これらは、アニメーションを有効化時に再生し、無効化時に一時停止することを指定します。

```css live-sample___basic-example
.animated {
  animation: rotate 3s infinite linear;
  animation-trigger: --t play pause;
}
.animated.longer {
  animation-trigger: --longer-t play pause;
}
```

`.trigger` 要素は、以下のプロパティを介して `.animated` 要素のトリガーを作成します。

- {{cssxref("timeline-trigger-name")}} の値を `--t` に設定します。これは `.animated` 要素の `animation-trigger` プロパティ値で参照されている識別子と一致し、2 つを関連付けます。
- {{cssxref("timeline-trigger-source")}} を [`view()`](/ja/docs/Web/CSS/Reference/Properties/animation-timeline/view) の値にしています。タイムライントリガーをビュー進行タイムラインに設定し、タイムライントリガーを提供する要素を最も近いスクロール祖先要素にします。
- {{cssxref("timeline-trigger-activation-range")}} を `contain 25% contain 75%` にします。`contain` 範囲は、トリガー要素がスクロールポート内に完全に入った時点から、スクロールポートから出始める時点までの範囲です。この値は、トリガーの有効化範囲を `contain` 範囲の `25%` の位置から始まり、範囲の `75%` の位置で終わるように設定します。つまり、有効化範囲はスクロールポートの中央半分です。

`.trigger.longer` 要素は、以下のプロパティを介して `.animated.longer` 要素のトリガーを作成します。

- {{cssxref("timeline-trigger-name")}} の値を `--longer-t` にして、`--t` を上書きします。これは `.animated.longer` 要素の `animation-trigger` プロパティ値で参照されている識別子と一致し、2 つを関連付けます。
- `timeline-trigger-active-range` を `cover 0% cover 100%` に設定します。`cover` 範囲は、トリガー要素がスクロールポートに入り始めた時点から、スクロールポートから完全に出た時点までの範囲です。つまり、作動範囲は追跡対象の要素の一部がスクロールポート内にある間です。

```css live-sample___basic-example
.trigger {
  timeline-trigger-name: --t;
  timeline-trigger-source: view();
  timeline-trigger-activation-range: contain 25% contain 75%;
}
.trigger.longer {
  timeline-trigger-name: --longer-t;
  timeline-trigger-active-range: cover 0% cover 100%;
}
```

```css hidden live-sample___basic-example
@supports not (timeline-trigger-active-range: contain 0%) {
  body::before {
    content: "このブラウザーは timeline-trigger-active-range プロパティに対応していません";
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

{{EmbedLiveSample("basic-example", "100%", "240")}}

コンテンツを上方向にスクロールしてみてください。追跡対象の `.trigger` 要素がスクロールポートの上から 4 分の 1 の位置に達すると、両方のアニメーションの再生が開始します。スクロールを続けると、最初のアニメーションはトリガー要素がスクロールポートを 75% 通過したときに一時停止します。一方、2 つ目のアニメーションはトリガー要素がスクロールポートから完全に出るまで一時停止しません。

これは、作動範囲がトリガーが作動状態を維持する時間を延長する一方、有効化が発生する場所は変更しないためです。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{cssxref("timeline-trigger-active-range-end")}}, {{cssxref("timeline-trigger-active-range-start")}}
- {{cssxref("animation-trigger")}}
- {{cssxref("timeline-trigger-name")}}、{{cssxref("timeline-trigger-source")}}、{{cssxref("timeline-trigger-activation-range")}}
- 一括指定の {{cssxref("timeline-trigger")}} プロパティ
- {{cssxref("trigger-scope")}}
- {{cssxref("animation-action")}} type
- [CSS スクロール駆動アニメーションの使用](/ja/docs/Web/CSS/Guides/Animation_triggers/Using_scroll-triggered_animations)
- [CSS アニメーショントリガー](/ja/docs/Web/CSS/Guides/Animation_triggers)モジュール
- [CSS アニメーション](/ja/docs/Web/CSS/Guides/Animations)モジュール

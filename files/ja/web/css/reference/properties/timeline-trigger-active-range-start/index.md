---
title: "`timeline-trigger-active-range-start` プロパティ"
short-title: timeline-trigger-active-range-start
slug: Web/CSS/Reference/Properties/timeline-trigger-active-range-start
l10n:
  sourceCommit: 1a2a5b56a689b441ebf3be91b90f15746c5a5a01
---

{{SeeCompatTable}}

**`timeline-trigger-active-range-start`** は [CSS](/ja/docs/Web/CSS) のプロパティで、[スクロール駆動アニメーション](/ja/docs/Web/CSS/Guides/Animation_triggers/Using_scroll-triggered_animations)のトリガーの作動範囲の先頭を指定します。

## 構文

```css
/* キーワード */
timeline-trigger-active-range-start: auto;
timeline-trigger-active-range-start: normal;

/* <length-percentage> */
timeline-trigger-active-range-start: 10%;
timeline-trigger-active-range-start: 50px;

/* 名前付きタイムライン範囲 */
timeline-trigger-active-range-start: contain;
timeline-trigger-active-range-start: exit;

/* 名前付きタイムラインと <length-percentage> */
timeline-trigger-active-range-start: entry -5%;
timeline-trigger-active-range-start: contain 100px;

/* 複数の範囲の先頭値 */
timeline-trigger-active-range-start:
  contain -10px,
  entry 5%;

/* グローバル値 */
timeline-trigger-active-range-start: inherit;
timeline-trigger-active-range-start: initial;
timeline-trigger-active-range-start: revert;
timeline-trigger-active-range-start: revert-layer;
timeline-trigger-active-range-start: unset;
```

### 値

このプロパティは、カンマ区切りの以下の値のリストとして指定します。

- `auto`
  - : {{cssxref("timeline-trigger-activation-range-start")}} プロパティの値を指定します。これがデフォルト値です。
- `normal`
  - : `normal` 範囲の先頭、つまり `0%` を指定します。[ビュー進行タイムライン](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines#view_progress_timelines)の {{cssxref("timeline-trigger-source")}} では `cover 0%` と、[スクロール進行タイムライン](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines#scroll_progress_timelines)では `scroll 0%` と同等です。
- {{cssxref("length-percentage")}}
  - : `normal` タイムラインの先頭からの長さまたはパーセント値を指定します。パーセント値は [`normal`](#normal) タイムライン範囲の長さからの相対値です。
- {{cssxref("timeline-range-name")}}
  - : `cover`、`contain`、`entry`、`exit`、`entry-crossing`、`exit-crossing`、`scroll` のタイムライン範囲の先頭、つまり `0%` を指定します。
- `<timeline-range-name>` `<length-percentage>`
  - : 指定された[名前付きタイムライン範囲](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timeline_range_names)の先頭からの長さまたはパーセント値を指定します。パーセント値は名前付き範囲の長さからの相対値です。

## 解説

`timeline-trigger-active-range-start` プロパティは、トリガーの[作動範囲](/ja/docs/Web/CSS/Reference/Properties/timeline-trigger-active-range#description)の先頭を、トリガーの有効化範囲の先頭を指定する {{cssxref("timeline-trigger-activation-range-start")}} と同じかタイムライン上でそれより前の値に明示的に設定するために使用できます。

作動範囲は、有効化が発生した後にトリガーが作動状態を維持する範囲です。追跡対象の要素が有効化範囲に入ると有効化が発生し、作動範囲から出ると無効化が発生します。デフォルトでは、作動範囲は有効化範囲と同じ場所で始まります。このプロパティは緩衝地帯を作成し、ユーザーが有効化の開始位置を行き来したときにリセットが早すぎることを防ぐために使用します。追跡対象の要素が作動範囲から出た場合にのみ、トリガーは不活性になります。

`timeline-trigger-active-range-start` のデフォルト値は `auto` で、{{cssxref("timeline-trigger-activation-range-start")}} と同じ名前付き範囲とオフセットを設定します。タイムライン範囲、オフセット、またはその両方として指定した場合、このプロパティは作動範囲の先頭を `timeline-trigger-activation-range-start` の値とは独立した位置に設定します。範囲先頭の位置が有効化範囲を延長しない場合は効果がありません。

`normal` の値は、作動範囲の先頭をデフォルトの名前付き範囲の先頭に設定します。ビュー進行タイムライン（{{cssxref("timeline-trigger-source")}} が [`view()`](/ja/docs/Web/CSS/Reference/Properties/animation-timeline/view) 関数に設定される場合）は [`cover 0%`](/ja/docs/Web/CSS/Reference/Values/timeline-range-name#cover)、スクロール進行タイムライン（`timeline-trigger-source` が [`scroll()`](/ja/docs/Web/CSS/Reference/Properties/animation-timeline/scroll) 関数に設定される場合）は [`scroll 0%`](/ja/docs/Web/CSS/Reference/Values/timeline-range-name#scroll) に解決されます。

`timeline-trigger-active-range-start` プロパティのその他の値は、以下を設定するために使用できます。

- `normal` 範囲からのオフセット
  - : `<length>` または `<percentage>` の値は、[`cover`](/ja/docs/Web/CSS/Reference/Values/timeline-range-name#cover) または [`scroll`](/ja/docs/Web/CSS/Reference/Values/timeline-range-name#scroll) の `normal` タイムラインの先頭からのオフセットを指定します。負の値は先頭を外側にずらし、作動範囲を長くします。正の値は作動範囲の先頭を内側にずらし、範囲を短くします。
- 特定の名前付き範囲の先頭
  - : `<timeline-range-name>` の値は、名前付きタイムライン範囲に沿った `0%` のオフセットを指定します。名前付き範囲は `cover`、`contain`、`entry`、`exit`、`entry-crossing`、`exit-crossing`、`scroll` のいずれかです。[タイムラインの範囲名について](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timeline_range_names)を参照してください。
- 特定の名前付き範囲からのオフセット
  - : `<timeline-range-name>` と `<length>` または `<percentage>` の値をどちらも指定した場合、先頭は名前付き範囲の先頭から指定された距離だけずれます。パーセント値は指定された範囲からの相対値です。[パーセント値を使用したインセットの設定](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timeline_insets#setting_insets_using_percentages)を参照してください。

`timeline-trigger-active-range-start` プロパティは、{{cssxref("timeline-trigger-active-range-end")}} プロパティとともに、{{cssxref("timeline-trigger-active-range")}} 一括指定プロパティで設定でき、この一括指定プロパティはさらに {{cssxref("timeline-trigger")}} 一括指定プロパティで設定できます。

### 複数の範囲先頭値の指定

単一の `timeline-trigger-active-range-start` 宣言でカンマ区切りの複数の値を指定すると、{{cssxref("timeline-trigger-name")}} プロパティに現れる順序でタイムライントリガーに適用されます。トリガーの数と `timeline-trigger-active-range-start` プロパティの値の数が一致しない場合は、[複数のアニメーションプロパティ値](/ja/docs/Web/CSS/Guides/Animations/Using#setting_multiple_animation_property_values)と同じ方法で適用されます。

例えば、複数の `timeline-trigger-name` の値が設定されていて、`timeline-trigger-active-range-start` の値が 1 つだけ設定されている場合、`timeline-trigger-active-range-start` はすべての `timeline-trigger-name` に適用されます。`timeline-trigger-active-range-start` の値が 2 つ以上設定されている場合は、すべてのタイムライントリガーに `timeline-trigger-active-range-start` の値が設定されるまで、`timeline-trigger-name` の間で循環的に使用されます。

次の宣言を見てみましょう。

```css
timeline-trigger-name: --my-trigger, --my-other-trigger, --another-trigger;
timeline-trigger-active-range-start:
  contain,
  entry 5%;
```

この場合、`--my-trigger` は範囲先頭 `contain` を使用し、`--my-other-trigger` は範囲先頭 `entry 5%` を使用します。名前は 3 つですが範囲先頭は 2 つしかないため、範囲先頭が循環的に使用されます。そのため、3 番目のトリガー名 `--another-trigger` は範囲先頭 `contain` を使用します。

## 公式定義

{{cssinfo}}

## 形式文法

{{csssyntax}}

## 例

### 基本的な使い方

この例では、トリガーの作動範囲を延長した場合の効果を示します。これは、2 つの同一のトリガー付きアニメーションを比較し、一方のアニメーショントリガーの作動範囲の先頭を `timeline-trigger-active-range-start` プロパティで外側にずらします。

#### HTML

マークアップには、アニメーションを適用する要素 2 つとトリガーを作成する要素 2 つの計 4 つの {{htmlelement("div")}} 要素に加え、ページをスクロールさせるための簡単なテキストコンテンツがあります。簡略化のため、テキストコンテンツは非表示にしています。

```html
<div class="animated">アニメーションします</div>
<div class="animated longer">より長くアニメーションします</div>

...
<section>
  <div class="trigger">トリガーを作成します</div>
  <div class="trigger longer">より長いトリガーを作成します</div>
</section>
...
```

```html hidden live-sample___basic-example
<div class="animated">アニメーションします</div>
<div class="animated longer">より長くアニメーションします</div>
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

{{cssxref("animation")}} 一括指定を使用して、`rotate` アニメーションを `.animated` 要素に適用します。関連付けられたトリガーがない場合、この要素はページの読み込み時にアニメーションを開始します。`animation-trigger` プロパティは、アニメーションをトリガーされたアニメーションにします。その値はそれぞれ `timeline-trigger-name` の `--t` と `--longer-t` を参照し、同じ `<animation-action>` の値である `play` と `pause` を定義します。これらは、アニメーションを有効化時に再生し、無効化時に一時停止することを指定します。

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

- 値が `--t` の {{cssxref("timeline-trigger-name")}}。これは `.animated` 要素の `animation-trigger` プロパティ値で参照されている識別子と一致し、2 つを関連付けます。
- [`view()`](/ja/docs/Web/CSS/Reference/Properties/animation-timeline/view) の値を持つ {{cssxref("timeline-trigger-source")}}。タイムライントリガーをビュー進行タイムラインに設定し、タイムライントリガーを提供する要素を最も近いスクロール祖先要素にします。
- {{cssxref("timeline-trigger-activation-range")}} を `contain 50% contain 100%` に設定します。`contain` 範囲は、トリガー要素がスクロールポート内に完全に入った時点から、スクロールポートから出始める時点までの範囲です。この値はトリガーの有効化範囲を `contain` 範囲の `50%` の位置から始まり（追跡対象の要素の下端がスクロールポートの中央に到達した時点）、要素の上端がスクロールポートから初めて出る時点の `100%` で終わるように設定します。

`.trigger.longer` 要素は、以下のプロパティを介して `.animated.longer` 要素のトリガーを作成します。

- （`--t` を上書きする）値が `--longer-t` の {{cssxref("timeline-trigger-name")}}。これは `.animated.longer` 要素の `animation-trigger` プロパティ値で参照されている識別子と一致し、2 つを関連付けます。

- `timeline-trigger-active-range-start` を `contain 0%` に設定します。これは、トリガーの下端がスクロールポートの下端に位置するタイミングです。

```css live-sample___basic-example
.trigger {
  timeline-trigger-name: --t;
  timeline-trigger-source: view();
  timeline-trigger-activation-range: contain 50% contain 100%;
}
.trigger.longer {
  timeline-trigger-name: --longer-t;
  timeline-trigger-active-range-start: contain 0%;
}
```

```css hidden live-sample___basic-example
@supports not (timeline-trigger-active-range-start: contain 0%) {
  body::before {
    content: "このブラウザーは timeline-trigger-active-range-start プロパティに対応していません";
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

コンテンツを上方向にスクロールしてみてください。追跡対象の `.trigger` 要素がスクロールポートの中央に達すると、両方のアニメーションの再生が開始し、スクロールポートの上端から出始めると再生が停止します。

続いて下方向にスクロールすると、追跡対象の要素の上端がスクロールポートの上端に達して要素がスクロールポート内に完全に入ったときに、両方のアニメーションの再生が開始します。一方目のアニメーションは、追跡対象の要素がスクロールポートの中央を通過して有効化範囲から出ると一時停止します。2 つ目のアニメーションは、トリガー要素がスクロールポートの下端から出始めるまで一時停止しません。これは、2 つ目のアニメーションの作動範囲がトリガーが作動状態を維持する時間を延長するためです。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{cssxref("timeline-trigger-active-range-end")}}
- 一括指定の {{cssxref("timeline-trigger-active-range")}} プロパティ
- {{cssxref("timeline-trigger-activation-range-end")}}
- {{cssxref("timeline-trigger-name")}}、{{cssxref("timeline-trigger-source")}}、{{cssxref("timeline-trigger-activation-range")}}
- 一括指定の {{cssxref("timeline-trigger")}} プロパティ
- [CSS スクロール駆動アニメーションの使用](/ja/docs/Web/CSS/Guides/Animation_triggers/Using_scroll-triggered_animations)
- [CSS アニメーショントリガー](/ja/docs/Web/CSS/Guides/Animation_triggers)モジュール
- [CSS アニメーション](/ja/docs/Web/CSS/Guides/Animations)モジュール

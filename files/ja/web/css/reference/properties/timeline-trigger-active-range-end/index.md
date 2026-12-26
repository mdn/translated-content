---
title: "`timeline-trigger-active-range-end` プロパティ"
short-title: timeline-trigger-active-range-end
slug: Web/CSS/Reference/Properties/timeline-trigger-active-range-end
l10n:
  sourceCommit: 1a2a5b56a689b441ebf3be91b90f15746c5a5a01
---

{{SeeCompatTable}}

**`timeline-trigger-active-range-end`** は [CSS](/ja/docs/Web/CSS) のプロパティで、[スクロール駆動アニメーション](/ja/docs/Web/CSS/Guides/Animation_triggers/Using_scroll-triggered_animations)のトリガーの作動範囲の末尾を指定します。

## 構文

```css
/* キーワード */
timeline-trigger-active-range-end: auto;
timeline-trigger-active-range-end: normal;

/* <length-percentage> */
timeline-trigger-active-range-end: 80%;
timeline-trigger-active-range-end: 400px;

/* 名前付きタイムライン範囲 */
timeline-trigger-active-range-end: contain;
timeline-trigger-active-range-end: exit;

/* 名前付きタイムラインと <length-percentage> */
timeline-trigger-active-range-end: exit -10px;
timeline-trigger-active-range-end: contain 110%;

/* 複数の範囲の末尾値 */
timeline-trigger-active-range-end:
  contain 110%,
  exit -10px;

/* グローバル値 */
timeline-trigger-active-range-end: inherit;
timeline-trigger-active-range-end: initial;
timeline-trigger-active-range-end: revert;
timeline-trigger-active-range-end: revert-layer;
timeline-trigger-active-range-end: unset;
```

### 値

このプロパティは、カンマ区切りの以下の値のリストとして指定します。

- `auto`
  - : {{cssxref("timeline-trigger-activation-range-end")}} プロパティの値を指定します。これがデフォルト値です。
- `normal`
  - : `normal` 範囲の末尾、つまり `100%` を指定します。[ビュー進行タイムライン](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines#view_progress_timelines)の {{cssxref("timeline-trigger-source")}} では `cover 100%` と、[スクロール進行タイムライン](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines#scroll_progress_timelines)では `scroll 100%` と同等です。
- {{cssxref("length-percentage")}}
  - : `normal` タイムラインの先頭からの長さまたはパーセント値を指定します。パーセント値は [`normal`](#normal) タイムライン範囲の長さからの相対値です。
- {{cssxref("timeline-range-name")}}
  - : `cover`、`contain`、`entry`、`exit`、`entry-crossing`、`exit-crossing`、`scroll` のタイムライン範囲の末尾、つまり `100%` を指定します。
- `<timeline-range-name>` `<length-percentage>`
  - : 指定された[名前付きタイムライン範囲](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timeline_range_names)の先頭からの長さまたはパーセント値を指定します。パーセント値は名前付き範囲の長さからの相対値です。

## 解説

`timeline-trigger-active-range-end` プロパティは、トリガーの[作動範囲](/ja/docs/Web/CSS/Reference/Properties/timeline-trigger-active-range#description)の末尾を、トリガーの有効化範囲の末尾を指定する {{cssxref("timeline-trigger-activation-range-end")}} と同じかタイムライン上でそれより先の値に明示的に設定するために使用できます。

作動範囲は、有効化が発生した後にトリガーが作動状態を維持する範囲です。追跡対象の要素が有効化範囲に入ると有効化が発生し、作動範囲から出ると無効化が発生します。デフォルトでは、作動範囲は有効化範囲と同じ場所で終わります。このプロパティは緩衝地帯を作成し、ユーザーが有効化範囲の末尾を行き来したときにリセットが早すぎることを防ぐために使用します。追跡対象の要素が作動範囲から出た場合にのみ、トリガーは不活性になります。

`timeline-trigger-active-range-end` のデフォルト値は `auto` で、{{cssxref("timeline-trigger-activation-range-end")}} と同じ名前付き範囲とオフセットを設定します。タイムライン範囲、オフセット、またはその両方として指定した場合、このプロパティは作動範囲の末尾を `timeline-trigger-activation-range-end` の値とは独立した位置に設定します。その値が有効化範囲の末尾を延長しない場合は効果がありません。

`normal` の値は、作動範囲の末尾をデフォルトの名前付き範囲の末尾に設定します。ビュー進行タイムライン（{{cssxref("timeline-trigger-source")}} が [`view()`](/ja/docs/Web/CSS/Reference/Properties/animation-timeline/view) 関数に設定される場合）は [`cover 100%`](/ja/docs/Web/CSS/Reference/Values/timeline-range-name#cover)、スクロール進行タイムライン（`timeline-trigger-source` が [`scroll()`](/ja/docs/Web/CSS/Reference/Properties/animation-timeline/scroll) 関数に設定される場合）は [`scroll 100%`](/ja/docs/Web/CSS/Reference/Values/timeline-range-name#scroll) に解決されます。

`timeline-trigger-active-range-end` プロパティのその他の値は、以下を設定するために使用できます。

- `normal` 範囲からのオフセット
  - : `<length>` または `<percentage>` の値は、`normal` タイムラインの先頭からのオフセットを指定します。繰り返しになりますが、デフォルトでは `cover` または `scroll` になります。負の値は末尾を外側にずらし、作動範囲を長くします。正の値は作動範囲の末尾を内側にずらし、範囲を短くします。
- 特定の名前付き範囲の末尾
  - : `<timeline-range-name>` の値は、名前付きタイムライン範囲の先頭から `100%` ずれた位置を指定します。名前付き範囲は `cover`、`contain`、`entry`、`exit`、`entry-crossing`、`exit-crossing`、`scroll` のいずれかです。[タイムラインの範囲名について](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timeline_range_names)を参照してください。
- 特定の名前付き範囲からのオフセット
  - : `<timeline-range-name>` と `<length>` または `<percentage>` の値をどちらも指定した場合、末尾は名前付き範囲の先頭から指定された距離だけずれます。パーセント値は指定された範囲からの相対値です。[パーセント値を使用したインセットの設定](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timeline_insets#setting_insets_using_percentages)を参照してください。

値が有効化範囲の末尾より前の位置に設定された場合は、値が `auto` に設定されているのと同じように、`timeline-trigger-activation-range-end` の値が使用されます。

`timeline-trigger-active-range-end` プロパティは、{{cssxref("timeline-trigger-active-range-start")}} プロパティとともに、{{cssxref("timeline-trigger-active-range")}} 一括指定プロパティで設定でき、この一括指定プロパティはさらに {{cssxref("timeline-trigger")}} 一括指定プロパティで設定できます。

### 複数の範囲末尾値の指定

単一の `timeline-trigger-active-range-end` 宣言でカンマ区切りの複数の値を指定すると、{{cssxref("timeline-trigger-name")}} プロパティに現れる順序でタイムライントリガーに適用されます。トリガーの数と `timeline-trigger-active-range-end` プロパティの値の数が一致しない場合は、[複数のアニメーションプロパティ値](/ja/docs/Web/CSS/Guides/Animations/Using#setting_multiple_animation_property_values)と同じ方法で適用されます。

例えば、複数の `timeline-trigger-name` の値が設定されていて、`timeline-trigger-active-range-end` の値が 1 つだけ設定されている場合、`timeline-trigger-active-range-end` はすべての `timeline-trigger-name` に適用されます。`timeline-trigger-active-range-end` の値が 2 つ以上設定されている場合は、すべてのタイムライントリガーに `timeline-trigger-active-range-end` の値が設定されるまで、`timeline-trigger-name` の間で循環的に使用されます。

次の宣言を見てみましょう。

```css
timeline-trigger-name: --my-trigger, --my-other-trigger, --another-trigger;
timeline-trigger-active-range-end:
  110%,
  exit 300px;
```

この場合、`--my-trigger` は範囲末尾 `110%` を使用し、`--my-other-trigger` は範囲末尾 `exit 300px` を使用します。名前は 3 つですが範囲末尾は 2 つしかないため、範囲末尾が循環的に使用されます。そのため、3 番目のトリガー名 `--another-trigger` は範囲末尾 `110%` を使用します。

## 公式定義

{{cssinfo}}

## 形式文法

{{csssyntax}}

## 例

### 基本的な使い方

この例では、トリガーの作動範囲を延長した場合の効果を示します。これは、2 つの同一のトリガー付きアニメーションを比較し、一方のアニメーショントリガーの作動範囲の末尾を `timeline-trigger-active-range-end` プロパティで外側にずらします。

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

{{cssxref("animation")}} 一括指定を使用して、`rotate` アニメーションを `.animated` 要素に適用します。関連付けられたトリガーがない場合、この要素はページの読み込み時にアニメーションを開始します。`animation-trigger` プロパティは、アニメーションをトリガーされたアニメーションにします。その値はそれぞれ `timeline-trigger-name` の `--t` と `--longer-t` を参照し、`<animation-action>` の値として `play` と `pause` を 2 つ定義します。これらは、アニメーションを有効化時に再生し、無効化時に一時停止することを指定します。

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
- {{cssxref("timeline-trigger-activation-range-end")}} を `contain 50%` に設定します。`contain` 範囲は、トリガー要素がスクロールポート内に完全に入った時点から、スクロールポートから出始める時点までの範囲です。この値はトリガーの有効化範囲を範囲の `50%` の位置で終わるように設定します。この位置は、要素がスクロールポート内で垂直方向に中央にあるときに到達します。

`.trigger.longer` 要素は、以下のプロパティを介して `.animated.longer` 要素のトリガーを作成します。

- （`--t` を上書きする）値が `--longer-t` の {{cssxref("timeline-trigger-name")}}。これは `.animated.longer` 要素の `animation-trigger` プロパティ値で参照されている識別子と一致し、2 つを関連付けます。

- `timeline-trigger-active-range-end` を `cover 100%` に設定します。`cover` 範囲は、トリガー要素がスクロールポートに最初に入り始めた時点から、完全にスクロールポートから出た時点までの範囲です。

```css live-sample___basic-example
.trigger {
  timeline-trigger-name: --t;
  timeline-trigger-source: view();
  timeline-trigger-activation-range-end: contain 50%;
}
.trigger.longer {
  timeline-trigger-name: --longer-t;
  timeline-trigger-active-range-end: cover 100%;
}
```

```css hidden live-sample___basic-example
@supports not (timeline-trigger-active-range-end: cover 100%) {
  body::before {
    content: "このブラウザーは timeline-trigger-active-range-end プロパティに対応していません";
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

コンテンツを上方向にスクロールしてみてください。追跡対象の `.trigger` 要素が最初に表示されると、両方のアニメーションの再生が開始します。一方の要素のアニメーションは、トリガーが `contain` タイムラインの `50%` に達したときに一時停止します。もう一方の要素は、トリガーがビューポートから完全に出たときにのみ一時停止します。

両方のアニメーションが一時停止した後、再び下方向にスクロールすると、トリガー要素が `50%` の位置に達したときに両方のアニメーションの再生が再開します。これは、作動範囲がトリガーが作動状態を維持する時間を延長する一方、有効化が発生する場所は変更しないためです。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{cssxref("timeline-trigger-active-range-start")}}
- 一括指定の {{cssxref("timeline-trigger-active-range")}} プロパティ
- {{cssxref("timeline-trigger-activation-range-start")}}
- {{cssxref("timeline-trigger-name")}}、{{cssxref("timeline-trigger-source")}}、{{cssxref("timeline-trigger-activation-range")}}
- 一括指定の {{cssxref("timeline-trigger")}} プロパティ
- [CSS スクロール駆動アニメーションの使用](/ja/docs/Web/CSS/Guides/Animation_triggers/Using_scroll-triggered_animations)
- [CSS アニメーショントリガー](/ja/docs/Web/CSS/Guides/Animation_triggers)モジュール
- [CSS アニメーション](/ja/docs/Web/CSS/Guides/Animations)モジュール

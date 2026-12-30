---
title: "`timeline-trigger-activation-range-end` プロパティ"
short-title: timeline-trigger-activation-range-end
slug: Web/CSS/Reference/Properties/timeline-trigger-activation-range-end
l10n:
  sourceCommit: 1a2a5b56a689b441ebf3be91b90f15746c5a5a01
---

{{SeeCompatTable}}

**`timeline-trigger-activation-range-end`** は [CSS](/ja/docs/Web/CSS) のプロパティで、[スクロール駆動アニメーション](/ja/docs/Web/CSS/Guides/Animation_triggers/Using_scroll-triggered_animations)のトリガーの有効化範囲の末尾を指定します。

## 構文

```css
/* キーワード */
timeline-trigger-activation-range-end: normal;

/* <length-percentage> */
timeline-trigger-activation-range-end: 80%;
timeline-trigger-activation-range-end: 400px;

/* 名前付きタイムライン範囲 */
timeline-trigger-activation-range-end: contain;
timeline-trigger-activation-range-end: exit;

/* 名前付きタイムラインと <length-percentage> */
timeline-trigger-activation-range-end: entry 110%;
timeline-trigger-activation-range-end: contain 600px;

/* 複数の範囲の末尾値 */
timeline-trigger-activation-range-end:
  contain,
  entry 100%;

/* グローバル値 */
timeline-trigger-activation-range-end: inherit;
timeline-trigger-activation-range-end: initial;
timeline-trigger-activation-range-end: revert;
timeline-trigger-activation-range-end: revert-layer;
timeline-trigger-activation-range-end: unset;
```

### 値

このプロパティは、カンマ区切りの以下の値のリストとして指定します。

- `normal`
  - : デフォルト値です。[ビュー進行タイムライン](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines#view_progress_timelines)の {{cssxref("timeline-trigger-source")}} では `cover 100%` と、[スクロール進行タイムライン](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines#scroll_progress_timelines)では `scroll 100%` と同等です。
- {{cssxref("length-percentage")}}
  - : `<length>` または `<percentage>` としてオフセットを指定します。オフセットは `normal` タイムラインの先頭からの距離です。パーセント値は `normal` タイムラインの範囲の長さからの相対値です。
- {{cssxref("timeline-range-name")}}
  - : `cover`、`contain`、`entry`、`exit`、`entry-crossing`、`exit-crossing`、`scroll` のタイムライン範囲の末尾 (`100%`) を指定します。
- `<timeline-range-name>` `<length-percentage>`
  - : 指定された[名前付きタイムライン範囲](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timeline_range_names)の先頭からの長さまたはパーセント値によるオフセットを指定します。パーセント値は名前付きタイムラインの長さからの相対値です。

## 解説

`timeline-trigger-activation-range-end` プロパティは、トリガーの[有効化範囲](/ja/docs/Web/CSS/Reference/Properties/timeline-trigger-activation-range#description)の末尾を、タイムライン範囲、オフセット、またはその両方として明示的に指定するために使用できます。

トリガーの有効化範囲は、関連付けられたスクロールポートに沿った範囲で、その範囲内で [CSS スクロール駆動アニメーション](/ja/docs/Web/CSS/Guides/Animation_triggers/Using_scroll-triggered_animations)のトリガーが有効になります。追跡対象の要素が有効化範囲に入ると有効化が発生し、作動範囲から出ると無効化が発生します。

`normal` 値は、有効化範囲の末尾をデフォルトの名前付き範囲の末尾に設定します。これは、[ビュー進行タイムライン](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines#view_progress_timelines)では `cover 100%` と、[スクロール進行タイムライン](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines#scroll_progress_timelines)では `scroll 100%` と同等です。

`timeline-trigger-activation-range-end` のその他の値は、以下を設定するために使用できます。

- `normal` 範囲からのオフセット
  - : `<length>` または `<percentage>` の値は、`normal` タイムラインの先頭からのオフセットを指定します。繰り返しになりますが、ビュー進行タイムラインのソースではデフォルトで `cover 100%` になり、スクロール進行タイムラインのソースでは `scroll 100%` になります。負の値は末尾を外側にずらし、有効化範囲を長くします。正の値は有効化範囲の末尾を内側にずらし、範囲を短くします。
- 特定の名前付き範囲の末尾
  - : `<timeline-range-name>` の値は、名前付きタイムライン範囲に沿った `100%` のオフセットを指定します。名前付き範囲は `cover`、`contain`、`entry`、`exit`、`entry-crossing`、`exit-crossing`、`scroll` のいずれかです。[タイムラインの範囲名について](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timeline_range_names)を参照してください。
- 特定の名前付き範囲からのオフセット
  - : `<timeline-range-name>` と `<length>` または `<percentage>` の値をどちらも指定した場合、末尾は名前付き範囲の先頭から指定された距離だけずれます。パーセント値は指定された範囲に対する相対値です。[パーセント値を使用したインセットの設定](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timeline_insets#setting_insets_using_percentages)を参照してください。

デフォルトでは、作動範囲は有効化範囲と同じです。{{cssxref("timeline-trigger-active-range-end")}} または {{cssxref("timeline-trigger-active-range")}} プロパティを使用すると、作動範囲の末尾を延長し、作動範囲を有効化範囲より長くできます。これは、小さな有効化範囲でアニメーションをトリガーし、より広い範囲ではトリガーを作動状態のままにしたい場合に便利です。

`timeline-trigger-activation-range-end` プロパティは、{{cssxref("timeline-trigger-activation-range-start")}} プロパティとともに、{{cssxref("timeline-trigger-activation-range")}} 一括指定プロパティで設定でき、この一括指定プロパティはさらに {{cssxref("timeline-trigger")}} 一括指定プロパティで設定できます。

### 複数の範囲末尾値の指定

カンマ区切りの `timeline-trigger-activation-range-end` 宣言で複数の値を指定すると、それぞれの値は {{cssxref("timeline-trigger-name")}} プロパティに名前が現れる順序で、各タイムライントリガーに適用されます。トリガーの数と `timeline-trigger-activation-range-end` プロパティの値の数が一致しない場合は、[複数のアニメーションプロパティ値](/ja/docs/Web/CSS/Guides/Animations/Using#setting_multiple_animation_property_values)と同じ方法で適用されます。

- `timeline-trigger-activation-range-end` の値の数が `timeline-trigger-name` の値の数を上回る場合、余分な範囲値は破棄されます。
- トリガー名の数が範囲の数より多い場合、すべての `timeline-trigger-name` の値に `timeline-trigger-activation-range-end` の値が設定されるまで、値が循環的に使用されます。
- 複数の `timeline-trigger-name` の値が設定されていて、`timeline-trigger-activation-range-end` の値が 1 つだけ設定されている場合、その `timeline-trigger-activation-range-end` の値はすべての `timeline-trigger-name` に適用されます。

## 公式定義

{{cssinfo}}

## 形式文法

{{csssyntax}}

## 例

### 基本的な使い方

この例では、独自の `timeline-trigger-activation-range-end` 値を設定して、スクロール駆動アニメーションのトリガーの有効化範囲の末尾を内側にずらしています。

#### HTML

マークアップには、アニメーションを適用する要素とトリガーを作成する要素の 2 つの {{htmlelement("div")}} 要素に加え、ページをスクロールさせるための簡単なテキストコンテンツがあります。簡略化のため、テキストコンテンツは非表示にしています。

```html
<div class="animated">アニメーションします</div>

...

<div class="trigger">トリガーを作成します</div>

...
```

```html hidden live-sample___basic-example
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

{{cssxref("animation")}} 一括指定を使用して、`rotate` アニメーションを `.animated` 要素に適用します。関連付けられたトリガーがない場合、この要素はページの読み込み時にアニメーションを開始します。`animation-trigger` プロパティは、アニメーションをトリガーされたアニメーションにします。その値は `timeline-trigger-name` の `--t` を参照し、`<animation-action>` の値として `play` と `pause` を指定します。これらは、アニメーションを有効化時に再生し、無効化時に一時停止することを指定します。

```css live-sample___basic-example
.animated {
  animation: rotate 3s infinite linear;
  animation-trigger: --t play pause;
}
```

`.trigger` 要素は、以下のプロパティを介して `.animated` 要素のトリガーを作成します。

- 値が `--t` の {{cssxref("timeline-trigger-name")}}。これは `.animated` 要素の `animation-trigger` プロパティ値で参照されている識別子と一致し、2 つを関連付けます。
- [`view()`](/ja/docs/Web/CSS/Reference/Properties/animation-timeline/view) の値を持つ {{cssxref("timeline-trigger-source")}}。タイムライントリガーをビュー進行タイムラインに設定し、タイムライントリガーを提供する要素を最も近いスクロール祖先要素にします。
- `timeline-trigger-activation-range-end` を `contain 60%` に設定します。`contain` 範囲は、トリガー要素がスクロールポート内に完全に入った時点から、スクロールポートから出始める時点までの範囲です。この値はトリガーの有効化範囲の末尾を `contain` 範囲の `60%` に設定します。

```css live-sample___basic-example
.trigger {
  timeline-trigger-name: --t;
  timeline-trigger-source: view();
  timeline-trigger-activation-range-end: contain 60%;
}
```

明示的に設定されていない場合、{{cssxref("timeline-trigger-activation-range-start")}} の値はデフォルトで `normal` になり、この場合は `cover 0%` になります。これは `cover` 範囲の先頭であり、追跡対象の要素がスクロールポートの末端の辺に入り始めると有効化が発生することを意味します。

```css hidden live-sample___basic-example
@supports not (timeline-trigger-activation-range-end: contain 60%) {
  body::before {
    content: "このブラウザーは timeline-trigger-activation-range-end プロパティに対応していません";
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

コンテンツを上方向にスクロールしてみてください。追跡対象の `.trigger` 要素がスクロールポートの末端の辺に最初に表示されると、アニメーションの再生が開始され、タイムライン範囲を `60%` 上方向にスクロールした時点で一時停止します。下方向にスクロールすると効果が逆になり、トリガー要素が `60%` の位置に達したときにアニメーションの再生が再開し、トリガー要素が末端の辺に達すると再び一時停止します。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{cssxref("timeline-trigger-activation-range-start")}}
- 一括指定の {{cssxref("timeline-trigger-activation-range")}} プロパティ
- {{cssxref("timeline-trigger-name")}}、{{cssxref("timeline-trigger-source")}}、{{cssxref("timeline-trigger-active-range")}}
- 一括指定の {{cssxref("timeline-trigger")}} プロパティ
- [CSS スクロール駆動アニメーションの使用](/ja/docs/Web/CSS/Guides/Animation_triggers/Using_scroll-triggered_animations)
- [CSS アニメーショントリガー](/ja/docs/Web/CSS/Guides/Animation_triggers)モジュール
- [CSS アニメーション](/ja/docs/Web/CSS/Guides/Animations)モジュール

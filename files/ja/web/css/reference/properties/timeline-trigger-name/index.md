---
title: "`timeline-trigger-name` プロパティ"
short-title: timeline-trigger-name
slug: Web/CSS/Reference/Properties/timeline-trigger-name
l10n:
  sourceCommit: 1a2a5b56a689b441ebf3be91b90f15746c5a5a01
---

{{SeeCompatTable}}

**`timeline-trigger-name`** は [CSS](/ja/docs/Web/CSS) のプロパティで、[スクロール駆動アニメーション](/ja/docs/Web/CSS/Guides/Animation_triggers/Using_scroll-triggered_animations)のトリガーの識別子を指定します。

## 構文

```css
/* キーワード */
timeline-trigger-name: none;

/* 単一の二重ダッシュ付き識別子 */
timeline-trigger-name: --my-trigger;
timeline-trigger-name: --my-other-trigger;

/* 複数の二重ダッシュ付き識別子 */
timeline-trigger-name: --my-trigger, --my-other-name;

/* グローバル値 */
timeline-trigger-name: inherit;
timeline-trigger-name: initial;
timeline-trigger-name: revert;
timeline-trigger-name: revert-layer;
timeline-trigger-name: unset;
```

### 値

カンマ区切りの 1 つ以上の {{cssxref("dashed-ident")}} の値、またはキーワード `none` として指定します。

- `none`
  - : 要素がスクロール駆動アニメーションのトリガーを定義しないことを指定します。
- {{cssxref("dashed-ident")}}
  - : タイムライントリガーの名前を指定します。

## 解説

`timeline-trigger-name` プロパティは、[CSS スクロール駆動アニメーション](/ja/docs/Web/CSS/Guides/Animation_triggers/Using_scroll-triggered_animations)のトリガーを識別する名前を 1 つ以上指定します。この識別子は {{cssxref("animation-trigger")}} プロパティ値の中で使用します。

例えば、次のようになります。

```css
.trigger {
  timeline-trigger-name: --my-trigger;
  timeline-trigger-source: view();
}
```

これらの宣言を設定した要素は、`--my-trigger` という名前のトリガーを作成します。トリガーによるアニメーション制御用のタイムラインを作成するには `timeline-trigger-source` の宣言が必要です。この場合、`view()` の値は[無名ビュー進行タイムライン](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines#anonymous_view_progress_timeline_the_view_function)を作成します。

生成される {{domxref("ViewTimeline")}} は、最も近い祖先スクロール要素のブロック軸に沿った `.trigger` 要素の位置を追跡します。追跡対象の要素がスクロールポート内の特定の位置にスクロールされたとき、トリガーが有効化・無効化されます。

{{cssxref("animation-trigger")}} プロパティを `--my-trigger` に設定したアニメーション対象要素は、すべて `--my-trigger` トリガーによってアニメーションが制御されます。

```css
.animated {
  animation: rotate 3s infinite linear both;
  animation-trigger: --my-trigger play-once;
}
```

各 `animation-trigger` の値は、トリガーを識別する `<dashed-ident>` と、トリガーが有効化されたとき、および任意で無効化されたときに行う処理を指定する 1 つまたは 2 つの {{cssxref("animation-action")}} キーワードの、計 2 つまたは 3 つの要素で構成されます。この場合、アニメーションは有効化されたときに 1 回再生します。

アニメーション対象要素は自身のトリガーを作成できます。これを実現するには、`timeline-trigger-name` プロパティと `animation-trigger` プロパティの値に同じ `<dashed-ident>` を含めます。

```css
.animatedAndTrigger {
  animation: rotate 3s infinite linear both;
  animation-trigger: --my-trigger play-once;

  timeline-trigger-name: --my-trigger;
  timeline-trigger-source: view();
}
```

`timeline-trigger-name` プロパティは、{{cssxref("timeline-trigger-source")}}、{{cssxref("timeline-trigger-activation-range")}}、{{cssxref("timeline-trigger-active-range")}} プロパティとともに、{{cssxref("timeline-trigger")}} 一括指定プロパティで設定できます。

### 複数のトリガー名

同じトリガーの `timeline-trigger-name` の値に、カンマ区切りの複数の `<dashed-ident>` の値を指定できます。つまり、複数の識別子で参照できるということです。これは、編集できない定義済みの `animation-trigger` の値を使用する複数のコンポーネントに、ページ上でアニメーションをトリガーしたい場合に便利です。

複数の `timeline-trigger-name` の値を使用して、すべてのアニメーション用のトリガーを作成できます。

```css
.trigger {
  timeline-trigger-name: --animation-trigger-1, --animation-trigger-2;
  timeline-trigger-source: view();
}
```

同じ `timeline-trigger-name` リスト内で同じ `<dashed-ident>` を複数回指定した場合、最後のものだけがトリガーを定義します。それ以前のものは効果がありません。

複数の要素が同じトリガー名でトリガーを定義している場合、スコープが設定されていなければソース順で最後の要素が定義したトリガーが使用されます。詳細は {{cssxref("trigger-scope")}} を参照してください。

## 公式定義

{{cssinfo}}

## 形式文法

{{csssyntax}}

## 例

### 基本的な使い方

この例では、基本的なスクロール駆動アニメーションを作成する方法を示します。`timeline-trigger-name` プロパティを使用してトリガーに名前を付け、アニメーション対象要素の `animation-trigger` プロパティ内でその名前を参照します。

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

アニメーション対象の `<div>` 要素の {{cssxref("position")}} を `fixed` に設定し、スクロールポートの左上近くに配置して、アニメーションの開始時と停止時が確認できるようにします。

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

次に、後で使用する `rotate` アニメーションの {{cssxref("@keyframes")}} を定義します。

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

`animation` 一括指定を使用して、`rotate` アニメーションを `.animated` 要素に適用します。関連付けられたトリガーがない場合、この要素はページの読み込み時にアニメーションを開始します。`animation-trigger` プロパティは、アニメーションをトリガーされたアニメーションにします。その値は `timeline-trigger-name` の `--t` を参照し、`<animation-action>` の値として `play` と `pause` を指定します。これらは、アニメーションを有効化時に再生し、無効化時に一時停止することを指定します。

```css live-sample___basic-example
.animated {
  animation: rotate 3s infinite linear;
  animation-trigger: --t play pause;
}
```

`.trigger` 要素は、以下のプロパティを介して `.animated` 要素のトリガーを作成します。

- `timeline-trigger-name` を `--t` に設定します。これはアニメーション対象要素の `animation-trigger` プロパティ値で参照されている識別子と一致し、2 つを関連付けます。
- {{cssxref("timeline-trigger-source")}} を [`view()`](/ja/docs/Web/CSS/Reference/Properties/animation-timeline/view) に設定します。これによりタイムライントリガーはビュー進行タイムラインに設定され、タイムライントリガーを提供する要素は最も近いスクロール祖先要素になります。

```css live-sample___basic-example
.trigger {
  timeline-trigger-name: --t;
  timeline-trigger-source: view();
}
```

#### 結果

{{EmbedLiveSample("basic-example", "100%", "240")}}

コンテンツを上方向にスクロールしてみてください。追跡対象の `.trigger` 要素の一部がスクロールポートに現れるとアニメーションが再生され、どちらかの辺からスクロールポートを完全に出るとアニメーションが一時停止します。

### アニメーション対象要素をトリガーにする

この例では、アニメーション対象要素が自身のトリガーを作成する方法を示します。

#### HTML

今回は、マークアップに 1 つの {{htmlelement("div")}} 要素だけが含まれます。

```html
<div>自身のトリガーを作成します</div>
```

簡略化のため、ページをスクロールさせるテキストコンテンツは非表示にしています。

```html hidden live-sample___same-element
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

<div>自身のトリガーを作成します</div>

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

前景色と背景色を反転させる `invert-colors` のキーフレームアニメーションを定義します。

```css hidden live-sample___same-element
body {
  width: 80%;
  margin: 0 auto;
  font-family: "Helvetica", "Arial";
  font-size: 1.3rem;
}

div {
  height: 100px;
  background: orange;
  border: 5px solid black;
}
```

```css live-sample___same-element
@keyframes invert-colors {
  from {
    background: orange;
    color: black;
  }

  to {
    background: black;
    color: orange;
  }
}
```

`timeline-trigger-name` の `--t` を参照する `animation-trigger` の値を設定します。また、`<animation-action>` の値として `play-forwards` と `play-backwards` を指定します。これらは、有効化時にアニメーションを順方向に再生し、無効化時に逆方向に再生するよう設定します。

同じ `<div>` に次のプロパティを設定します。

- `timeline-trigger-name` を `--t` に設定します。これにより、`<div>` が自身のアニメーション用トリガーを作成します。
- `timeline-trigger-source` を [`view()`](/ja/docs/Web/CSS/Reference/Properties/animation-timeline/view) に設定します。これによりタイムライントリガーはビュー進行タイムラインに設定され、タイムライントリガーを提供する要素は最も近いスクロール祖先要素になります。
- {{cssxref("timeline-trigger-activation-range")}} を [`contain`](/ja/docs/Web/CSS/Reference/Values/timeline-range-name#contain) に設定します。これは、追跡対象の要素がスクロールポート内に完全に入ったときにトリガーが有効化されることを意味します。{{cssxref("timeline-trigger-active-range")}} はデフォルトで `auto` のため、作動範囲は有効化範囲と同じになります。そのため、要素がスクロールポート内に完全に入った状態を失うとトリガーは無効化されます。これは、要素の一部がスクロールポートに入ったときにトリガーを有効化し、完全にスクロールポートから出たときにのみ無効化するデフォルトの有効化範囲および作動範囲である [`cover`](/ja/docs/Web/CSS/Reference/Values/timeline-range-name#cover)とは対照的です。デフォルトでは、要素が表示範囲外になったときに逆方向再生が発生します。

```css live-sample___same-element
div {
  animation: invert-colors 0.6s ease-in both;

  animation-trigger: --t play-forwards play-backwards;

  timeline-trigger-name: --t;
  timeline-trigger-source: view();
  timeline-trigger-activation-range: contain;
}
```

```css hidden live-sample___basic-example live-sample___same-element
@supports not (timeline-trigger-name: --t) {
  body::before {
    content: "このブラウザーは timeline-trigger-name プロパティに対応していません";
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

{{EmbedLiveSample("same-element", "100%", "240")}}

コンテンツを上方向にスクロールしてみてください。追跡対象の要素がスクロールポート内に完全に入った後にアニメーションが再生され、スクロールポートから出始めると一時停止します。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{cssxref("animation-trigger")}}
- {{cssxref("timeline-trigger-source")}}、{{cssxref("timeline-trigger-activation-range")}}、{{cssxref("timeline-trigger-active-range")}}
- 一括指定の {{cssxref("timeline-trigger")}} プロパティ
- {{cssxref("trigger-scope")}}
- {{cssxref("animation-action")}} 型
- [CSS スクロール駆動アニメーションの使用](/ja/docs/Web/CSS/Guides/Animation_triggers/Using_scroll-triggered_animations)
- [CSS アニメーショントリガー](/ja/docs/Web/CSS/Guides/Animation_triggers)モジュール
- [CSS アニメーション](/ja/docs/Web/CSS/Guides/Animations)モジュール

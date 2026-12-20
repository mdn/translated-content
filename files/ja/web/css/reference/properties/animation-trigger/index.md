---
title: "`animation-trigger` プロパティ"
short-title: animation-trigger
slug: Web/CSS/Reference/Properties/animation-trigger
l10n:
  sourceCommit: 1a2a5b56a689b441ebf3be91b90f15746c5a5a01
---

{{SeeCompatTable}}

**`animation-trigger`** は [CSS](/ja/docs/Web/CSS) のプロパティで、要素に宣言された [CSS アニメーション](/ja/docs/Web/CSS/Guides/Animations)をトリガーアニメーションにするかどうかを指定します。トリガーアニメーションにする場合は、どのトリガーを使うか、またトリガーが有効になったときや無効になったときにどう動作するかも指定します。このプロパティは[スクロールトリガーアニメーション](/ja/docs/Web/CSS/Guides/Animation_triggers/Using_scroll-triggered_animations)の作成に使用します。

## 構文

```css
/* キーワード */
animation-trigger: none;

/* 1 つのトリガー */
animation-trigger: --my-trigger play;
animation-trigger: --my-other-trigger play-once;
animation-trigger: --my-trigger play-forwards play-backwards;
animation-trigger: --my-other-trigger play reset;

/* 複数の値 */
animation-trigger:
  none,
  -forwards play-backwards,
  --my-other-trigger play reset;

/* グローバル値 */
animation-trigger: inherit;
animation-trigger: initial;
animation-trigger: revert;
animation-trigger: revert-layer;
animation-trigger: unset;
```

### 値

値をカンマで区切ったリストとして指定します。それぞれの値は、キーワード `none`、または {{cssxref("dashed-ident")}} の後に 1 つか 2 つの {{cssxref("animation-action")}} 値を続けたものです。

- `none`
  - : 関連付けられたアニメーションはトリガーアニメーションではありません。
- {{cssxref("dashed-ident")}}
  - : アニメーションをトリガーするトリガーの名前を定義する独自の識別子です。
- {{cssxref("animation-action")}}
  - : `<animation-action>` です。キーワードは `none`、`play`、`play-forwards`、`play-backwards`、`play-once`、`pause`、`replay`、`reset` のいずれかです。

## 解説

`animation-trigger` プロパティは、アニメーション対象の要素のアニメーションをどのトリガーで制御するかを指定します。`none` 以外の値を指定すると、アニメーションは[スクロールトリガーアニメーション](/ja/docs/Web/CSS/Guides/Animation_triggers/Using_scroll-triggered_animations)になります。

### トリガーの定義

トリガーは、追跡対象の要素の {{cssxref("timeline-trigger-name")}} プロパティで定義する `<dashed-ident>` 値によって識別されます。

例:

```css
.animated {
  animation: rotate 3s infinite linear both;
  animation-trigger: --my-trigger play;
}
```

この場合、`timeline-trigger-name` に `--my-trigger` を指定した要素が、トリガーに定義された有効化範囲に入るとアニメーションが再生されます。

ここでは、{{cssxref("timeline-trigger")}} 一括指定プロパティで `timeline-trigger-name` を設定してトリガーを作成します。`.trigger` は `.animated` 要素を含む任意の要素にできます。

```css
.trigger {
  timeline-trigger: --my-trigger view();
}
```

要素にアニメーションと `animation-trigger` の両方が設定されていても、同じ `<dashed-ident>` を `timeline-trigger-name` の値として設定したスクロール要素が存在しない場合、そのアニメーションにはトリガーがなく、再生されることはありません。

### トリガーアニメーションのアクションの定義

`animation-trigger` の値では、トリガーが有効化されたときと無効化されたときのアニメーションの動作を指定するため、`<dashed-ident>` の後に 1 つか 2 つの {{cssxref("animation-action")}} キーワードを含める必要があります。`<animation-action>` を 2 つ指定した場合、1 つ目は有効化時のアクション、2 つ目は無効化時のアクションです。`<animation-action>` を 1 つだけ指定した場合は有効化時のアクションとなり、無効化時には何も起きません。

例:

```css
.animated {
  animation: rotate 3s infinite linear both;
  animation-trigger: --my-trigger play-forwards play-backwards;
}
```

トリガーが有効化されるとアニメーションは `play-forwards` で再生され、無効化されると `play-backwards` で再生されます。

`<animation-action>` 値は 8 種類あり、それぞれ異なるアニメーション動作を行います。

`play-forwards play-backwards` の指定は一般的なパターンです。たとえば、トリガーが有効になったとき（要素がスクロールされて表示範囲に入ったときなど）に要素をアニメーションで表示し、トリガーが無効になったとき（要素が表示範囲外にスクロールされたときなど）に再びアニメーションで非表示にするためによく使います。

`play-once` アクションは、通常、単独で使うか `play-once pause` の一部として使います。有効化時のアクションに `play-once` を設定すると、要素がスクロールされて表示範囲に入ったときにアニメーションが 1 回だけ再生されます。無効化時に `pause` を追加すると、トリガーが作動範囲の外にスクロールされたときにアニメーションが一時停止します。トリガーが再び有効になると、一時停止した位置からアニメーションが再開します。

それぞれのキーワード値の例や詳細については、{{cssxref("animation-action")}} データ型を参照してください。

### 複数のトリガーで 1 つのアニメーションをトリガーする

複数の要素にトリガーを定義し、それぞれで同じアニメーションをトリガーするには、アニメーション対象の要素にアニメーションを複数回指定し、それぞれの `animation` インスタンスに異なるトリガーを設定する必要があります。

例:

```css
.animated {
  animation:
    spinOnce 2s 1 ease-out,
    spinOnce 2s 1 ease-out;
  animation-trigger:
    --t1 play-forwards play-backwards,
    --t2 play-forwards play-backwards;
}

.trigger1 {
  timeline-trigger: --t1 view();
}

.trigger2 {
  timeline-trigger: --t2 view();
}
```

動作する例については、[同じアニメーションに複数のトリガーを設定する](#同じアニメーションに複数のトリガーを設定する)を参照してください。

### `animation` 一括指定によるリセット

`animation-trigger` プロパティは、{{cssxref("animation")}} 一括指定のリセットのみのサブプロパティです。つまり、トリガー名やアニメーションアクションを `animation` 一括指定に含めることはできませんが、`animation` 一括指定を設定すると `animation-trigger` は初期値の `none` にリセットされます。そのため、宣言リストでは対応する `animation` プロパティの後に `animation-trigger` を設定するか、より詳細度の高いセレクターを持つ宣言ブロックで `animation-trigger` を宣言してください。

### 複数の `animation-trigger` 値

複数の `animation-trigger` 値の設定は、{{cssxref("animation")}} 一括指定プロパティやその他のアニメーションの個別指定プロパティに[複数の値を設定する](/ja/docs/Web/CSS/Guides/Animations/Using#複数のアニメーションプロパティ値の設定)場合と同様に動作します。

- `animation-name` 値を複数設定し、`animation-trigger` 値を 1 つだけ設定した場合、その `animation-trigger` はすべてのアニメーションに適用されます。
- `animation-trigger` 値をカンマ区切りで 2 つ以上設定した場合、すべてのアニメーションに `animation-trigger` 値が設定されるまで、値がアニメーション間で順に繰り返し適用されます。[複数のスクロールトリガーアニメーションを宣言する](/ja/docs/Web/CSS/Guides/Animation_triggers/Using_scroll-triggered_animations#複数のスクロールトリガーアニメーション)例を参照してください。

次の CSS を指定した場合:

```css
.animated {
  animation:
    fade-in linear 1s forwards,
    rotate infinite 5s both,
    shrink ease-in 3s forwards,
    color-change steps(5) 5s forwards;

  animation-trigger:
    --t1 play pause,
    --t2 forwards backwards;
}
.trigger1 {
  timeline-trigger: --t1 view();
}
.trigger2 {
  timeline-trigger: --t2 view();
}
```

アニメーション対象の要素に `animation-trigger: --t1 play pause, --t2 forwards backwards` を設定すると、`--t1` は `fade-in` と `shrink` アニメーションをトリガーし、`--t2` は `rotate` と `color-change` アニメーションをトリガーします。

## 形式定義

{{cssinfo}}

## 形式文法

{{csssyntax}}

## 例

### 基本的な使い方

この例では、有効化時に再生され、無効化時に一時停止するスクロールトリガーアニメーションの作成方法を示します。

#### HTML

マークアップには 2 つの {{htmlelement("div")}} 要素が含まれます。1 つはアニメーションさせる要素、もう 1 つはトリガーを作成する要素です。また、ページをスクロールできるように基本的なテキストコンテンツも含めます。簡潔にするため、テキストは省略しています。

```html
<div class="animated">アニメーション対象</div>

...

<div class="trigger">トリガーを作成</div>

...
```

```html hidden live-sample___basic-example
<div class="animated">アニメーション対象</div>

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

<div class="trigger">トリガーを作成</div>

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

`.animated` 要素の {{cssxref("position")}} を `fixed` に設定し、スクロールポートの左上付近に配置します。これにより、アニメーションの再生と一時停止を確認できます。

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

```css live-sample___basic-example live-sample___multiple-triggers
.animated {
  position: fixed;
  top: 25px;
  left: 25px;
}
```

次に、`rotate` アニメーションの {{cssxref("@keyframes")}} を定義します。

```css live-sample___basic-example live-sample___multiple-triggers
@keyframes rotate {
  from {
    rotate: 0deg;
  }

  to {
    rotate: 360deg;
  }
}
```

`animation` 一括指定を使って、`.animated` 要素に `rotate` アニメーションを適用します。トリガーが関連付けられていない場合、アニメーションはページの読み込み時に開始します。`animation-trigger` プロパティによって、これをトリガーアニメーションにします。この値は `--t` の `timeline-trigger-name` を参照し、2 つの `<animation-action>` 値 `play` と `pause` を指定します。これにより、有効化時にアニメーションが再生され、無効化時に一時停止します。

```css live-sample___basic-example
.animated {
  animation: rotate 3s infinite linear both;
  animation-trigger: --t play pause;
}
```

`.trigger` 要素に `--t` の `timeline-trigger-name` を設定します。この値は `.animated` の宣言ブロック内にある `animation-trigger` プロパティ値で参照する識別子であるため、両者が関連付けられ、アニメーション対象要素のトリガーが作成されます。また、{{cssxref("timeline-trigger-source")}} 値として [`view()`](/ja/docs/Web/CSS/Reference/Properties/animation-timeline/view) も指定します。これにより、トリガーは[ビュー進行タイムライン](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines#ビュー進行タイムライン)になり、作動範囲と有効化範囲の両方が `cover` タイムライン全体になります。これらは `timeline-trigger: view() --t` としてまとめて宣言することもできます。

```css live-sample___basic-example
.trigger {
  timeline-trigger-name: --t;
  timeline-trigger-source: view();
}
```

#### 結果

{{EmbedLiveSample("basic-example", "100%", "240")}}

コンテンツを上下にスクロールしてみてください。`.trigger` 要素の一部でもスクロールポートに入るとアニメーションが再生され、どちらかの端から完全に出ると一時停止します。

### アニメーション対象の要素にトリガーを作成させる

この例では、アニメーション対象の要素が自身のトリガーも作成する方法を示します。

#### HTML

今回は、マークアップには 1 つの {{htmlelement("div")}} 要素だけが含まれます。また、ページをスクロールできるように基本的なテキストコンテンツも含めます。簡潔にするため、コンテンツのマークアップは省略しています。

```html
<div>自身のトリガーを作成</div>
```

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

<div>自身のトリガーを作成</div>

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

背景色と前景色を反転させる `@keyframes` ブロックを作成します。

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

{{htmlelement("div")}} 要素に `animation` を設定し、600ms かけて色を滑らかに反転させます。また、`--t` の `timeline-trigger-name` を参照する `animation-trigger` 値も設定し、2 つの `<animation-action>` 値 `play-forwards` と `play-backwards` を含めます。これにより、有効化時にはアニメーションが順方向に再生され、無効化時には逆方向に再生されます。

さらに、`<div>` に `--t view() contain` の `timeline-trigger` 値を指定することで、この要素自身のアニメーション用トリガーを作成します。`timeline-trigger` 一括指定には、次の 3 つの個別指定プロパティ値が含まれます。

- {{cssxref("timeline-trigger-name")}} 値: `animation-trigger` プロパティで参照する `<dashed-ident>` 識別子です。
- {{cssxref("timeline-trigger-source")}} 値: [`view()`](/ja/docs/Web/CSS/Reference/Properties/animation-timeline/view) 値は、最も近いスクロール可能な祖先要素内で対象要素を追跡するビュー進行タイムラインを、トリガーのタイムラインとして設定します。
- {{cssxref("timeline-trigger-activation-range")}} 値: [`contain`](/ja/docs/Web/CSS/Reference/Values/timeline-range-name#contain) という {{cssxref("timeline-range-name")}} 値は、`<div>` がスクロールポート内に完全に入ったときにトリガーを有効化します。{{cssxref("timeline-trigger-active-range")}} の値を設定していないため、作動範囲は有効化範囲と同じです。そのため、スクロールポートから出始めるとトリガーは無効になります。

```css live-sample___same-element
div {
  animation: invert-colors 0.6s ease-in both;
  animation-trigger: --t play-forwards play-backwards;
  timeline-trigger: --t view() contain;
}
```

#### 結果

{{EmbedLiveSample("same-element", "100%", "240")}}

コンテンツを上にスクロールしてみてください。`<div>` がスクロールポート内に完全に入るとアニメーションが再生され、どちらかの端から一部でも出ると逆方向に再生されます。

### 同じアニメーションに複数のトリガーを設定する

この例では、同じアニメーションを制御する複数のトリガーを設定する方法を示します。[基本的な使い方の例](#基本的な使い方)と似ていますが、同じキーフレームアニメーションを複数のトリガーでトリガーします。

#### HTML

トリガーとして 3 つの `<div>` 要素を含めます。簡潔にするため、テキストコンテンツは省略しています。

```html
<div class="animated">アニメーション対象</div>

...

<div class="trigger1">トリガーを作成</div>

...

<div class="trigger2">別のトリガーを作成</div>

...

<div class="trigger3">さらに別のトリガーを作成</div>

...
```

```html hidden live-sample___multiple-triggers
<div class="animated">アニメーション対象</div>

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

<div class="trigger1">トリガーを作成</div>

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

<div class="trigger2">別のトリガーを作成</div>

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

<div class="trigger3">さらに別のトリガーを作成</div>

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

### CSS

```css hidden live-sample___multiple-triggers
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

.trigger1,
.trigger2,
.trigger3 {
  background: palegoldenrod;
}
```

`animation` 一括指定の値は、同じ `animation-name`（`rotate`）を 3 回適用する、カンマ区切りのアニメーションリストです。`animation-trigger` の値もカンマ区切りのリストで、各アニメーションインスタンスに 1 つずつ、3 つのアニメーショントリガーを指定します。

```css live-sample___multiple-triggers
.animated {
  animation:
    rotate 3s infinite linear both,
    rotate 3s infinite linear forwards,
    rotate 3s infinite linear forwards;
  animation-trigger:
    --t1 play-forwards play-backwards,
    --t2 play-forwards play-backwards,
    --t3 play-forwards play-backwards;
}
```

各トリガーの `<div>` 要素に、異なる名前のタイムライントリガーを定義します。これらの名前は、`.animated` 要素の `animation-trigger` プロパティで参照する名前に対応します。

```css live-sample___multiple-triggers
.trigger1 {
  timeline-trigger: --t1 view();
}

.trigger2 {
  timeline-trigger: --t2 view();
}

.trigger3 {
  timeline-trigger: --t3 view();
}
```

```css hidden live-sample___basic-example live-sample___same-element live-sample___multiple-triggers
@supports not (animation-trigger: --t play-forwards play-backwards) {
  body::before {
    content: "このブラウザーは animation-trigger プロパティに対応していません。";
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

{{EmbedLiveSample("multiple-triggers", "100%", "160")}}

コンテンツを上下にスクロールしてみてください。それぞれのトリガー要素が表示範囲に入るとアニメーションが有効になり、表示範囲から出ると無効になることを確認できます。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{cssxref("animation-action")}} データ型
- {{cssxref("timeline-trigger-name")}}、{{cssxref("timeline-trigger-source")}}、{{cssxref("timeline-trigger-activation-range")}}、{{cssxref("timeline-trigger-active-range")}}
- {{cssxref("timeline-trigger")}} 一括指定
- {{cssxref("trigger-scope")}}
- [CSS スクロールトリガーアニメーションの使用](/ja/docs/Web/CSS/Guides/Animation_triggers/Using_scroll-triggered_animations)
- [CSS アニメーショントリガー](/ja/docs/Web/CSS/Guides/Animation_triggers) モジュール
- [CSS アニメーション](/ja/docs/Web/CSS/Guides/Animations) モジュール
- [CSS スクロール駆動アニメーション](/ja/docs/Web/CSS/Guides/Scroll-driven_animations) モジュール

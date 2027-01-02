---
title: "`<animation-action>` データ型"
slug: Web/CSS/Reference/Values/animation-action
l10n:
  sourceCommit: 1a2a5b56a689b441ebf3be91b90f15746c5a5a01
---

{{SeeCompatTable}}

**`<animation-action>`** は列挙型のデータ型で、特定の状況でアニメーションをどのように動作させるかを指定するキーワード値を表します。例えば、トリガーが有効化・無効化されたときに[トリガー付きアニメーション](/ja/docs/Web/CSS/Guides/Animation_triggers)をどのように動作させるかを指定します。

`<animation-action>` キーワード値は、以下のプロパティで使用します。

- {{cssxref("animation-trigger")}}

## 構文

`<animation-action>` 列挙型は、以下の値のいずれかを使用して指定します。

- `none`
  - : アニメーションに対して何もアクションを指定しません。
- `play`
  - : アニメーションを再生、再開（一時停止中の場合）、または再開（現在終了している場合）します。再生方向は現在の再生方向と同じです。
- `play-forwards`
  - : `play` と同様ですが、必要に応じてアニメーションの {{domxref("Animation.playbackRate", "playbackRate")}} を調整し（負の場合は正に反転）、アニメーションが順方向に再生されます。
- `play-backwards`
  - : `play` と同様ですが、必要に応じてアニメーションの `playbackRate` を調整し（正の場合は負に反転）、アニメーションを逆方向に再生します。
- `play-once`
  - : `play` と同様ですが、アニメーションがすべての反復を再生し終えた後は、再びトリガーされません。アニメーションが一時停止中の場合は `play` と同様に再生を再開しますが、終了したアニメーションを再生し直すことは `play` と異なりありません。
- `pause`
  - : アニメーションを一時停止します。
- `replay`
  - : `play` と同様ですが、アニメーションを先頭に戻します。
- `reset`
  - : `pause` と同様ですが、アニメーションを先頭に戻します。

## 解説

`<animation-action>` 型は、特定の事象が発生したときにアニメーションがどのように動作するかを指定します。例えば、アニメーション対象要素に {{cssxref("animation-trigger")}} の値を設定してトリガー付きアニメーションにする場合、この値にはスペースで区切った 1 つまたは 2 つの `<animation-action>` の値を含めることができます。最初の値はトリガーが有効化されたときのアニメーションの動作を指定し、省略可能な 2 番目の値はトリガーが無効化されたときの動作を指定します。値を 1 つだけ指定した場合、トリガーが無効化されてもアニメーションの動作は変わらず、有効化時の動作を継続します。これは 2 番目の値に `none` を設定した場合と同じ効果があります。

よく使われるパターンは次のとおりです。

- UI 要素が画面内にスクロールして入るときに「アニメーションで表示」し、画面外にスクロールして出るときに再び「アニメーションで非表示」にする場合は、`play-forwards play-backwards` を使用することがとても一般的です。
- 要素が画面内にスクロールして入るときにアニメーションを再生し、画面外にスクロールして出るときにアニメーションを一時停止する場合は、`play pause` が一般的です。
- 要素が画面内にスクロールして入るときにアニメーションを一度だけ再生したい場合は、`play-once` が単独でよく使用されます。

8 つの `<animation-action>` の値は、異なるアニメーション動作を提供します。単独でどのように動作するかと、トリガーの有効化値や無効化値を変更した場合に生じる効果を理解することが重要です。

### アクションなしを指定

アクションを発生させないよう指定するには、`none` の値を使用します。

### アニメーションの再生

`play`、`play-forwards`、`play-backwards`、`play-once` のキーワード値はすべてアニメーションを再生させますが、それぞれ異なる正確な動作を指定します。

#### `play`

`play` を設定すると、{{cssxref("animation-iteration-count")}} プロパティで定義されたすべての反復を通してアニメーションを再生します。

`play` のみを設定した場合、アニメーションは有効化時に再生しますが、無効化アクションが指定されていないため無効化されません。

```css
animation-trigger: --t play;
```

`play` を `pause`、`replay`、`reset` と組み合わせると、有効化時に再生し、無効化時にそれぞれ `pause`、`replay`、`reset` を実行します。その後の有効化では、アニメーションを再度再生します。

```css
animation-trigger: --t play reset;
```

`play` を `play-backwards` と組み合わせると、有効化時に再生し、無効化時にはこれまで有効化時に順方向で再生したすべての反復を逆方向に再生します。

```css
animation-trigger: --t play play-backwards;
```

有効ですが、`play` と `play-once` を組み合わせる必要はありません。どちらも同じ動作になるからです。同様に、`play` と `play-forwards` を組み合わせる必要もありません。{{cssxref("animation-direction")}} が `reverse` または `alternate` に設定されている場合でも、`play-forwards` は `play` と同じ方向でアニメーションを再生するためです。

#### `play-forwards` と `play-backwards`

`play-forwards` と `play-backwards` を設定すると、すべての反復を通してアニメーションを再生します。ただし、再生方向はそれぞれ順方向または逆方向に変わります。これはアニメーションの {{domxref("Animation.playbackRate", "playbackRate")}} を調整することで実現し、{{cssxref("animation-direction")}} の値には影響しません。

有効化アクションとして `play-forwards` のみを指定することは、`play` のみを指定することと同じ効果があります。

```css
animation-trigger: --t play-forwards;
```

`play-forwards` と `play-backwards` を組み合わせると、有効化時に順方向で再生し、無効化時には有効化時に順方向で再生したすべての反復を逆方向に再生します。その後の有効化では、再び順方向で再生を開始します。

```css
animation-trigger: --t play-forwards play-backwards;
```

`play-forwards` と `pause`、`replay`、`reset` を組み合わせると、`play` と同じ効果になります。有効化時に再生し、無効化時に `pause`、`replay`、`reset` を実行します。その後の有効化では、アニメーションを再度再生します。

```css
animation-trigger: --t play-forwards pause;
```

`play-forwards` と `play` または `play-once` を組み合わせる意味はありません。これらのアクションはすべて実質的にアニメーションを順方向に再生するため、無効化時にも有効化時と同じことをしても識別可能な効果はありません。

有効化アクションとして `play-backwards` を使用しても、アニメーションがすでに反復の先頭にある場合は効果がありません。次の例では、アニメーションはすでに先頭にあるため再生されません。

```css
animation-trigger: --t play-backwards;
```

#### `play-once`

`play-once` を設定すると、アニメーションはすべての反復を通して再生しますが、一度だけ再生します。{{cssxref("animation-iteration-count")}} が `infinite` に設定されている場合、`play-once` と `play` / `play-forwards` の効果に大きな違いはありません。ただし、有限の値が設定されている場合は、次の動作が見られます。

`play-once` と `pause` を組み合わせると、有効化時に再生し、無効化時に一時停止します。ただし、アニメーションがすべての反復を再生し終えると、その後の有効化では再度再生されません。

```css
animation-trigger: --t play-once pause;
```

`play-once` と `replay` を組み合わせると、有効化時に再生し、無効化時に先頭から再度再生します。反復回数を超えることはありませんが、毎回アニメーションを先頭にリセットするため、その後の無効化では再度再生します。その後の有効化では、アニメーションは再度再生されません。

```css
animation-trigger: --t play-once replay;
```

`play-once` と `reset` を組み合わせると、有効化時に再生し、無効化時に先頭へリセットします。その後の有効化では、アニメーションを再度再生します。

```css
animation-trigger: --t play-once reset;
```

`play-once` と `play-backwards` を組み合わせると、有効化時に再生し、無効化時にすべての反復を逆方向に再生します。その後の有効化では再度再生されませんが、その後の無効化では再び逆方向に再生します。

```css
animation-trigger: --t play-once play-backwards;
```

### アニメーションの一時停止

`pause` の値は、有効化・無効化時に再生が到達した位置でアニメーションを一時停止します。ほかの値との組み合わせは前述しましたが、未説明だった有効化アクションとして `pause` を使用する例は次のとおりです。

```css
animation-trigger: --t pause play;
```

有効化時には再生せず、その後の無効化時に再生するという興味深い効果があります。これは、主体がスクロールポートから出るときだけアニメーションを再生したい場合に便利です。

`pause` と `reset` を組み合わせる意味はありません。どちらも実質的にアニメーションを一時停止しますが、`reset` はアニメーションを先頭に戻す点だけが異なるためです。アニメーションがまだ再生されていない場合、`reset` に識別可能な効果はありません。

### アニメーションのリセット

`replay` と `reset` の値は `pause` に似ていますが、次の点が異なります。

- `reset` はアニメーションを一時停止し、先頭に戻します。
- `replay` はアニメーションを先頭に戻してから、再度再生を開始します。

これらの値をほかの値と組み合わせる方法は前述しましたが、未説明だった有効化アクションとして使用する例があります。

例えば、次のようになります。

```css
animation-trigger: --t replay pause;
```

有効化時に（`play` のようなアクションと同様に）再生し、無効化時に一時停止するという興味深い効果があります。ただし、その後の有効化では、以前の再生状態に関係なく先頭から再度再生します。これは、主体がスクロールポートに入るときにアニメーションを再生し、スクロールポートから出るときに一時停止し、その後の各入場時に先頭から再生したい場合に便利です。

もう一つの興味深い例は次のとおりです。

```css
animation-trigger: --t reset play;
```

有効化時には再生せず、無効化時に再生するという興味深い効果があります。その後の有効化では、以前の再生状態に関係なく進行度を `0` にリセットします。これは、主体がスクロールポートから出るときにアニメーションを再生し、その後の各入場時に先頭へリセットしたい場合に便利です。

### ウェブアニメーション APIとの等価性

各 `<animation-action>` キーワードで指定される動作は、指定したアニメーションで [ウェブアニメーション API](/ja/docs/Web/API/Web_Animations_API) の各メソッドを呼び出すことと同等です。

- `play`
  - : アニメーションに対して {{domxref("Animation.play()")}} を呼び出すことと同等です。
- `play-forwards`
  - : 再生中のアニメーションの {{domxref("Animation.playbackRate")}} を絶対値の正の値に設定することと同等です。
- `play-backwards`
  - : 再生中のアニメーションの {{domxref("Animation.playbackRate")}} を絶対値の正の値に `-1` を掛けた値に設定することと同等です。
- `play-once`
  - : アニメーションに対して `Animation.play()` を呼び出すことと同等ですが、一度だけ再生します。
- `pause`
  - : アニメーションに対して {{domxref("Animation.pause()")}} を呼び出すことと同等です。
- `replay`
  - : 再生中のアニメーションの {{domxref("Animation.overallProgress")}} を `0` に設定することと同等です。
- `reset`
  - : 一時停止中のアニメーションの `Animation.overallProgress` を `0` に設定することと同等です。

## 形式文法

{{CSSSyntaxRaw(`<animation-action> = none | pause | play | play-backwards | play-forwards | play-once | replay | reset`)}}

## 例

### 基本的な使い方

この例では、トリガーの有効化時に順方向へ再生し、トリガーの無効化時に逆方向へ再生する、基本的なスクロール駆動アニメーションの作成方法を示します。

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

```css live-sample___basic-example live-sample___different-effects
@keyframes rotate {
  from {
    rotate: 0deg;
  }

  to {
    rotate: 360deg;
  }
}
```

`.animated` 要素に `rotate` アニメーションを適用します。次に、`timeline-trigger-name` の `--t` を参照し、2 つの `<animation-action>` の値 `play-forwards` と `play-backwards` を持つ `animation-trigger` の値を設定します。これらは、有効化時にアニメーションを再生し、無効化時に逆再生するよう指定します。

```css live-sample___basic-example
.animated {
  animation: rotate 1.5s infinite linear both;
  animation-trigger: --t play-forwards play-backwards;
}
```

`.trigger` 要素は、`timeline-trigger` を `--t view()` に設定してアニメーション対象の `<div>` のトリガーを作成します。この値には、アニメーション対象の `<div>` の `animation-trigger` プロパティ値で参照されている識別子（`timeline-trigger-name`）が含まれ、両者を関連付けます。以下も含まれます。

- [`view()`](/ja/docs/Web/CSS/Reference/Properties/animation-timeline/view) の `timeline-trigger-source` の値。タイムライントリガーをビュー進行タイムラインに設定し、タイムライントリガーを提供する要素を最も近いスクロール祖先要素にします。
- [`contain`](/ja/docs/Web/CSS/Reference/Values/timeline-range-name#contain) の {{cssxref("timeline-trigger-activation-range")}} の値。これは、`.trigger` 要素がスクロールポート内に完全に入ったときにトリガーが有効化されることを意味します。{{cssxref("timeline-trigger-active-range")}} はデフォルトで `auto` なので、その値は有効化範囲と同じになり、要素がスクロールポート内に完全に入った状態を失うとトリガーは無効化されます。

```css live-sample___basic-example
.trigger {
  timeline-trigger: --t view() contain;
}
```

#### 結果

{{EmbedLiveSample("basic-example", "100%", "240")}}

コンテンツを上方向にスクロールしてみてください。追跡対象の `<div>` がスクロールポート内に完全に現れるとアニメーションが再生され、どちらかの辺からスクロールポートから出始めると逆再生します。

### `<animation-action>` の値の比較

この例では、さまざまな `<animation-action>` の値を比較します。同じ回転アニメーションを並んだ同一の要素に適用し、`animation-trigger` の値を変えることで、各アクションの効果を比較できます。

#### HTML

5 つの {{htmlelement("div")}} 要素をそれぞれ数字付きで格納した {{htmlelement("section")}} 要素を含めます。また、簡略化のため非表示にしたテキストコンテンツでページをスクロールできるようにします。

```html
<section>
  <div class="one">1</div>
  <div class="two">2</div>
  <div class="three">3</div>
  <div class="four">4</div>
  <div class="five">5</div>
</section>
```

```html hidden live-sample___different-effects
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
  <div class="one">1</div>
  <div class="two">2</div>
  <div class="three">3</div>
  <div class="four">4</div>
  <div class="five">5</div>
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

各 `<div>` 要素に同じ {{cssxref("animation")}} を適用します。`rotate` アニメーションを無限に再生し、各反復を 2 秒間とします。また、各 `<div>` を直径 `50px` の色付き円にします。

```css hidden live-sample___different-effects
body {
  width: 80%;
  margin: 0 auto;
  font-family: "Helvetica", "Arial";
  font-size: 1.3rem;
}

div {
  display: flex;
  justify-content: center;
}

section {
  display: flex;
  justify-content: space-between;
}
```

```css live-sample___different-effects
div {
  animation: rotate 2s infinite linear both;
  height: 50px;
  width: 50px;
  border: 5px solid black;
  border-radius: 50%;
  background-color: orange;
}
```

次に、`<section>` 要素をアニメーションのトリガーを作成するよう設定し、`timeline-trigger` を `--t view() contain 20% contain 80%` にします。特別な点はありませんが、{{cssxref("timeline-trigger-activation-range")}} の値を設定し、{{cssxref("timeline-trigger-active-range")}} をデフォルトの `contain 20% contain 80%` にしています。これは、`<section>` 要素がスクロールポートの上方向へ約 `20%` スクロールしたときにトリガーが有効化され、約 `80%` スクロールしたときに無効化されることを意味します。これにより、有効化範囲がスクロールポート全体を占める場合より、`<animation-action>` の効果を明確に確認できます。

```css live-sample___different-effects
section {
  timeline-trigger: --t view() contain 20% contain 80%;
}
```

次に、各 `<div>` 要素に異なる {{cssxref("animation-trigger")}} プロパティの値を設定します。それぞれが `<section>` 要素の `timeline-trigger-name` を参照しますが、適用される `<animation-action>` の値の組み合わせは異なります。最後の `<div>` には、先ほど設定した値を上書きする新しい `animation` プロパティの値も追加します。反復回数を `infinite` ではなく `1` に設定している点以外は、元の `animation` プロパティと同じです。`animation-iteration-count` が `infinite` でない場合は、`play-once` の効果をわかりやすく示すことができます。`infinite` の場合は、結果に関係なく永遠に再生されるためです。

```css live-sample___different-effects
.one {
  animation-trigger: --t play-forwards play-backwards;
}

.two {
  animation-trigger: --t play;
}

.three {
  animation-trigger: --t play replay;
}

.four {
  animation-trigger: --t pause play;
}

.five {
  animation: rotate 2s 1 linear both;
  animation-trigger: --t play-once reset;
}
```

```css hidden live-sample___basic-example live-sample___different-effects
@supports not (animation-trigger: --t play-once reset) {
  body::before {
    content: "このブラウザーはスクロール駆動アニメーションに対応していません";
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

{{EmbedLiveSample("different-effects", "100%", "240")}}

`<section>` 要素と `<div>` 要素がスクロールポートに入る位置までスクロールします。それぞれの `<div>` 要素に注目しながらトリガーの有効化範囲の先頭と末尾を通過させ、各 `<animation-action>` の組み合わせの効果を確認してください。

効果は次のとおりです。

1. 最初の `<div>`（左端）は `play-forwards play-backwards` が設定されています。追跡対象の要素が有効化範囲に入ると、アニメーションが順方向に再生します。有効化範囲から出る（スクロールポートの上端または下端）と、逆方向に再生を開始します。
2. 2 番目の `<div>` は単一の `<animation-action>` である `play` が設定されています。追跡対象の要素が有効化範囲に入ると、アニメーションが再生を開始します。ただし、動作を変更する無効化アクションが設定されていないため、ページを再読み込みするまで永遠に再生し続けます。
3. 3 番目の `<div>` は `play replay` が設定されています。追跡対象の要素が有効化範囲に入ると、アニメーションが順方向に再生を開始します。有効化範囲から出ると、進行度を `0` にリセットしてから再度再生を開始します。
4. 4 番目の `<div>` は `pause play` が設定されています。追跡対象の要素が有効化範囲に入っても、一時停止状態なので再生しません。ただし、有効化範囲から出ると再生を開始します。その後、追跡対象の要素が有効化範囲内にいる間は一時停止し、範囲外にいる間は再生します。
5. 5 番目の `<div>`（右端、反復回数 `1`）は `play-once reset` が設定されています。追跡対象の要素が有効化範囲に入ると、アニメーションを一度再生します。有効化範囲から出ると、進行度を `0` にリセットして一時停止します。その後、追跡対象の要素が有効化範囲に入るたびに一度再生し、範囲から出るとリセットします。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{cssxref("animation-trigger")}}
- 一括指定の {{cssxref("timeline-trigger")}} プロパティ
- {{cssxref("timeline-trigger-name")}}, {{cssxref("timeline-trigger-source")}}, {{cssxref("timeline-trigger-activation-range")}}, and {{cssxref("timeline-trigger-active-range")}}
- {{cssxref("trigger-scope")}}
- [CSS スクロール駆動アニメーションの使用](/ja/docs/Web/CSS/Guides/Animation_triggers/Using_scroll-triggered_animations)
- [CSS アニメーショントリガー](/ja/docs/Web/CSS/Guides/Animation_triggers)モジュール
- [CSS アニメーション](/ja/docs/Web/CSS/Guides/Animations)モジュール

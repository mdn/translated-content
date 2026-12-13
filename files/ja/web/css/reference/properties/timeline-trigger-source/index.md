---
title: "`timeline-trigger-source` プロパティ"
short-title: timeline-trigger-source
slug: Web/CSS/Reference/Properties/timeline-trigger-source
l10n:
  sourceCommit: 1a2a5b56a689b441ebf3be91b90f15746c5a5a01
---

{{SeeCompatTable}}

**`timeline-trigger-source`** [CSS](/ja/docs/Web/CSS) プロパティは、[スクロール駆動アニメーション](/ja/docs/Web/CSS/Guides/Animation_triggers/Using_scroll-triggered_animations)を発生させるタイムラインを指定します。

## 構文

```css
/* キーワード */
timeline-trigger-source: none;
timeline-trigger-source: auto;

/* 名前付きタイムライン */
timeline-trigger-source: --my-timeline;

/* 無名スクロール進行タイムライン */
timeline-trigger-source: scroll();
timeline-trigger-source: scroll(x root);

/* 無名ビュー進行タイムライン */
timeline-trigger-source: view();
timeline-trigger-source: view(inline);
timeline-trigger-source: view(x 200px auto);

/* 複数のソース値 */
timeline-trigger-source: view(), none, --my-timeline;
timeline-trigger-source: scroll(x), auto, scroll(y root);

/* グローバル値 */
timeline-trigger-source: inherit;
timeline-trigger-source: initial;
timeline-trigger-source: revert;
timeline-trigger-source: revert-layer;
timeline-trigger-source: unset;
```

### 値

このプロパティには、次の値をカンマ区切りのリストとして指定します。

- `none`
  - : 要素のトリガーにソースがありません。どのタイムラインにも関連付けられておらず、アニメーションは実行されません。
- `auto`
  - : 要素のトリガーソースは、文書のデフォルトの時間ベースの {{domxref("DocumentTimeline")}} です。これがデフォルト値です。
- {{cssxref("dashed-ident")}}
  - : 要素は、[名前付きビュー進行タイムライン](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines#名前付きビュー進行タイムライン)をスクロール駆動アニメーションのトリガーとして作成します。
- [`scroll()`](/ja/docs/Web/CSS/Reference/Properties/animation-timeline/scroll)
  - : 要素は、[無名スクロール進行タイムライン](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines#無名スクロール進行タイムライン)をスクロール駆動アニメーションのトリガーとして作成します。
- [`view()`](/ja/docs/Web/CSS/Reference/Properties/animation-timeline/view)
  - : 要素は、[無名ビュー進行タイムライン](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines#無名ビュー進行タイムライン_view_関数)をスクロール駆動アニメーションのトリガーとして作成します。

## 解説

`timeline-trigger-source` プロパティは、スクロール駆動アニメーションを制御するタイムライントリガーを指定します。

例えば次のようにします。

```css
.trigger {
  timeline-trigger-name: --my-trigger;
  timeline-trigger-source: view();
}
```

結果として得られる {{domxref("ViewTimeline")}} は、最も近い祖先スクローラーのブロック軸に沿って `.trigger` 要素の位置を追跡します。
追跡対象の要素がスクロールポート内の特定の位置までスクロールされると、トリガーは有効化または無効化されます。
デフォルトでは、`timeline-trigger-source` に `view()` を設定すると、追跡対象の要素がスクロールポートに入り始めたときに有効化され、完全に出たときに無効化されます。

アニメーションさせる要素の {{cssxref("animation-trigger")}} プロパティで、前述のトリガーの `timeline-trigger-name` を参照すると、そのトリガーによって要素をアニメーションさせることができます。
`animation-trigger` の値はカンマ区切りのリストで、それぞれの項目にトリガー名と、トリガーの有効化時および無効化時にアニメーションが行う動作を指定する 1 つまたは 2 つの {{cssxref("animation-action")}} キーワードを含みます。

例えば次のようにします。

```css
.animated {
  animation: rotate 3s infinite linear both;
  animation-trigger: --my-trigger play-once;
}
```

アニメーションさせる要素とトリガーを作成する要素は、同じ要素にすることもできます。この場合、アニメーションさせる要素が独自のトリガーを作成します。

```css
.animatedAndTrigger {
  animation: rotate 3s infinite linear both;
  animation-trigger: --my-trigger play-once;

  timeline-trigger-name: --my-trigger;
  timeline-trigger-source: view();
}
```

`timeline-trigger-source` プロパティは、{{cssxref("timeline-trigger-name")}}、{{cssxref("timeline-trigger-activation-range")}}、{{cssxref("timeline-trigger-active-range")}} プロパティとともに、{{cssxref("timeline-trigger")}} 一括指定プロパティでも設定できます。

### トリガーソースの種類

トリガー付きアニメーションを作成するには、`timeline-trigger-source` プロパティに主に次の 3 種類の値のいずれかを設定します。

- [無名ビュー進行タイムライン](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines#無名ビュー進行タイムライン_view_関数)のトリガーを参照する [`view()`](/ja/docs/Web/CSS/Reference/Properties/animation-timeline/view) 関数。
  このトリガーは、トリガーを作成する要素の最も近いスクロール可能な祖先に作成されます。
  前述のように、これを使うと、要素（または別の要素）がスクロールポート内の特定のスクロールオフセットに達したときにアニメーションを開始し、別のスクロールオフセットに達したときにアニメーションを停止（または別の動作を）できます。
  例えば次のようにします。

  ```css
  timeline-trigger-name: --t;
  timeline-trigger-source: view();
  ```

- [無名スクロール進行タイムライン](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines#無名スクロール進行タイムライン)のトリガーを参照する [`scroll()`](/ja/docs/Web/CSS/Reference/Properties/animation-timeline/scroll) 関数。
  このトリガーは、ルート要素またはトリガーを作成する要素の最も近いスクローラーに作成できます。
  これを使うと、要素（または別の要素）が絶対スクロールオフセットに達したとき（例えば `600px` 上方向にスクロールしたとき）にアニメーションを開始し、別のオフセットに達したときにアニメーションを停止（または別の動作を）できます。
  例えば次のようにします。

  ```css
  timeline-trigger-name: --t;
  timeline-trigger-source: scroll();
  timeline-trigger-activation-range: 600px;
  ```

  > [!NOTE]
  > [`scroll()` の例](#スクロール進行タイムラインソースの基本的な使用方法)を参照してください。

- [名前付きビュー進行タイムライン](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines#名前付きビュー進行タイムライン)または[名前付きスクロール進行タイムライン](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines#名前付きスクロール進行タイムライン)を参照する {{cssxref("dashed-ident")}}。
  これを使うには、トリガーを作成する要素に {{cssxref("view-timeline-name")}} または {{cssxref("scroll-timeline-name")}} を設定し、`timeline-trigger-source` プロパティの値でその名前を参照します。
  例えば次のようにします。

  ```css
  view-timeline-name: --my-timeline;
  timeline-trigger-source: --my-timeline;
  ```

スクロール進行タイムラインは、ビュー進行タイムラインよりもスクロール駆動アニメーションでの有用性が低いと言えます。
任意の量をスクロールした後ではなく、スクロールポートに対するスクロールオフセットを基準にアニメーションを開始したい場合が多いためです。
任意の量を基準にすると、画面の小さい端末では画面外でアニメーションが発生する可能性があります。

### その他の値

`timeline-trigger-source` には、`auto` または `none` キーワードを設定することもできます。どちらもスクロール駆動ではないアニメーションになりますが、効果は異なります。

- デフォルト値の `auto` は、要素のトリガーソースを文書のデフォルトの時間ベースの {{domxref("DocumentTimeline")}} に設定します。その結果、要素に適用されたアニメーションはページ読み込み時に再生されます。
- `none` 値では要素のトリガーにソースがなくなるため、要素に適用されたアニメーションはまったく再生されません。

### 複数のソース

1 つの `timeline-trigger-source` プロパティに複数の値をカンマ区切りで指定すると、{{cssxref("timeline-trigger-name")}} が現れる順にタイムライントリガーへ適用されます。
トリガーの数と `timeline-trigger-source` プロパティの値の数が一致しない場合、[複数のアニメーションプロパティ値](/ja/docs/Web/CSS/Guides/Animations/Using#複数のアニメーションプロパティ値の設定)と同じ方法で適用されます。

例えば、複数の `timeline-trigger-name` 値が設定されていても、`timeline-trigger-source` 値が 1 つだけの場合、その値はすべての `timeline-trigger-name` に適用されます。
`timeline-trigger-source` 値が 2 つ設定されている場合は、すべての `timeline-trigger-name` に値が設定されるまで、値が順番に繰り返し適用されます。
このように続きます。

次の宣言を考えてみてください。

```css
timeline-trigger-name: --my-trigger, --my-other-trigger, --another-trigger;
timeline-trigger-source: view(), --my-source;
```

この場合、最初の名前は `view()` ソースを使用し、2 番目の名前は `--my-source` ソースを使用します。3 番目の名前は再び `view()` ソースを使用します。

## 形式定義

{{cssinfo}}

## 形式文法

{{csssyntax}}

## 例

### ビュー進行タイムラインソースの基本的な使用方法

この例では、無名ビュー進行タイムラインのトリガーソースを使用する基本的なスクロール駆動アニメーションを作成します。

#### HTML

マークアップには 2 つの {{htmlelement("div")}} 要素が含まれます。1 つはアニメーションさせる要素、もう 1 つはトリガーを作成する要素で、ページをスクロールさせるための基本的なテキストコンテンツも含まれています。
簡潔にするため、テキストは省略しています。

```html
<div class="animated">アニメーション中</div>

...

<div class="trigger">トリガーを作成します</div>

...
```

```html hidden live-sample___basic-view-progress-example live-sample___basic-scroll-progress-example
<div class="animated">アニメーション中</div>

<p>
  この段落は、ページをスクロールできるようにするためのサンプルテキストです。スクロールしてトリガー要素が表示される様子を確認できます。
</p>

<p>
  この段落は、ページをスクロールできるようにするためのサンプルテキストです。スクロールしてトリガー要素が表示される様子を確認できます。
</p>

<div class="trigger">トリガーを作成します</div>

<p>
  この段落は、ページをスクロールできるようにするためのサンプルテキストです。スクロールしてトリガー要素が表示される様子を確認できます。
</p>

<p>
  この段落は、ページをスクロールできるようにするためのサンプルテキストです。スクロールしてトリガー要素が表示される様子を確認できます。
</p>
```

#### CSS

アニメーションする `<div>` 要素の {{cssxref("position")}} は `fixed` に設定され、スクロールポートの左上付近に配置されます。これにより、アニメーションの開始と停止を確認できます。

```css hidden live-sample___basic-view-progress-example live-sample___basic-scroll-progress-example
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

```css live-sample___basic-view-progress-example live-sample___basic-scroll-progress-example
.animated {
  position: fixed;
  top: 25px;
  left: 25px;
}
```

次に、後で使用する `rotate` アニメーションの {{cssxref("@keyframes")}} を定義します。

```css live-sample___basic-view-progress-example live-sample___basic-scroll-progress-example
@keyframes rotate {
  from {
    rotate: 0deg;
  }

  to {
    rotate: 360deg;
  }
}
```

`animation` 一括指定プロパティを使って、`.animated` 要素に `rotate` アニメーションを適用します。
関連付けられたトリガーがなければ、この要素はページの読み込み時にアニメーションを開始します。
`animation-trigger` プロパティによって、トリガー付きアニメーションになります。
その値は `--t` という `timeline-trigger-name` を参照し、2 つの `<animation-action>` 値である `play` と `pause` を指定します。
これらの値は、有効化時にアニメーションを再生し、無効化時に一時停止することを指定します。

```css live-sample___basic-view-progress-example
.animated {
  animation: rotate 3s infinite linear;
  animation-trigger: --t play pause;
}
```

`.trigger` 要素は、次のプロパティを使ってアニメーションする `<div>` のトリガーを作成します。

- 値が `--t` の {{cssxref("timeline-trigger-name")}}。これは `.animated` 要素の `animation-trigger` プロパティ値で参照される識別子と一致し、両者を関連付けます。
- 値が [`view()`](/ja/docs/Web/CSS/Reference/Properties/animation-timeline/view) の `timeline-trigger-source`。これはタイムライントリガーをビュー進行タイムラインとして設定し、タイムライントリガーを提供する要素を最も近いスクロール可能な祖先要素にします。

```css live-sample___basic-view-progress-example
.trigger {
  timeline-trigger-name: --t;
  timeline-trigger-source: view();
}
```

#### 結果

{{EmbedLiveSample("basic-view-progress-example", "100%", "240")}}

コンテンツを上方向にスクロールしてみてください。`.trigger` の一部でもスクロールポートに現れるとアニメーションが再生され、どちらかの端から完全に出ると一時停止します。

### スクロール進行タイムラインソースの基本的な使用方法

この例は前の例とほぼ同じですが、今回は `timeline-trigger-source` に無名ビュー進行タイムラインではなく、無名スクロール進行タイムラインを設定します。

HTML と CSS はほぼ同じですが、今回は `.trigger` 要素の `timeline-trigger-source` に `view()` ではなく [`scroll()`](/ja/docs/Web/CSS/Reference/Properties/animation-timeline/scroll) を設定します。
これにより、要素の最も近いスクロール可能な祖先に無名スクロール進行タイムラインとしてトリガーが作成されます。

また、{{cssxref("timeline-trigger-activation-range")}} に `600px` を設定しています。
これは、追跡対象の要素が上方向に `600px` スクロールすると、トリガーが有効化（つまりアニメーションの再生が開始）されることを意味します。
これを設定しない場合、トリガーはページの読み込み時にすぐ有効化されます。

```css hidden live-sample___basic-scroll-progress-example
.animated {
  animation: rotate 3s infinite linear;
  animation-trigger: --t play pause;
}
```

```css live-sample___basic-scroll-progress-example
.trigger {
  timeline-trigger-name: --t;
  timeline-trigger-source: scroll();
  timeline-trigger-activation-range: 600px;
}
```

```css hidden live-sample___basic-view-progress-example live-sample___basic-scroll-progress-example
@supports not (timeline-trigger-source: scroll()) {
  body::before {
    content: "このブラウザーは timeline-trigger-source プロパティに対応していません。";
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

{{EmbedLiveSample("basic-scroll-progress-example", "100%", "240")}}

追跡対象の要素が上方向に `600px` スクロールすると、アニメーションが開始します。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{cssxref("timeline-trigger-name")}}, {{cssxref("timeline-trigger-activation-range")}}, および {{cssxref("timeline-trigger-active-range")}}
- {{cssxref("timeline-trigger")}} 一括指定プロパティ
- {{cssxref("animation-trigger")}}
- {{cssxref("animation-action")}} 型
- {{cssxref("trigger-scope")}}
- [CSS のスクロール駆動アニメーションの使用](/ja/docs/Web/CSS/Guides/Animation_triggers/Using_scroll-triggered_animations)
- [CSS アニメーショントリガー](/ja/docs/Web/CSS/Guides/Animation_triggers)モジュール
- [CSS アニメーション](/ja/docs/Web/CSS/Guides/Animations)モジュール

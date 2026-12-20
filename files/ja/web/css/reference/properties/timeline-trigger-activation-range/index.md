---
title: "`timeline-trigger-activation-range` プロパティ"
short-title: timeline-trigger-activation-range
slug: Web/CSS/Reference/Properties/timeline-trigger-activation-range
l10n:
  sourceCommit: 1a2a5b56a689b441ebf3be91b90f15746c5a5a01
---

{{SeeCompatTable}}

**`timeline-trigger-activation-range`** は [CSS](/ja/docs/Web/CSS) の[一括指定プロパティ](/ja/docs/Web/CSS/Guides/Cascade/Shorthand_properties)で、[スクロールトリガーアニメーション](/ja/docs/Web/CSS/Guides/Animation_triggers/Using_scroll-triggered_animations)のトリガーの有効化範囲の先頭と末尾を指定します。

## 構成要素のプロパティ

このプロパティは、次の CSS プロパティの一括指定です。

- {{cssxref("timeline-trigger-activation-range-start")}}
- {{cssxref("timeline-trigger-activation-range-end")}}

## 構文

```css
/* キーワード */
timeline-trigger-activation-range: normal;

/* 範囲の開始のみ */
/* オフセットのみ */
timeline-trigger-activation-range: 40%;
timeline-trigger-activation-range: 200px;
/* 名前付きタイムラインのみ */
timeline-trigger-activation-range: contain;
timeline-trigger-activation-range: entry;
/* 名前付きタイムラインとオフセット値 */
timeline-trigger-activation-range: exit 50%;
timeline-trigger-activation-range: contain 150px;

/* 範囲の開始と終了 */
timeline-trigger-activation-range: 20% 80%;
timeline-trigger-activation-range: entry exit;
timeline-trigger-activation-range: normal 20%;
timeline-trigger-activation-range: 20% normal;
/* 開始側のみオフセット */
timeline-trigger-activation-range: entry 10% 90%;
/* 終了側のみオフセット */
timeline-trigger-activation-range: 200px exit 300px;
/* 開始側と終了側の両方に名前付きタイムラインとオフセット */
timeline-trigger-activation-range: entry 0% exit 50%;
timeline-trigger-activation-range: contain 100px contain 90%;

/* 複数の範囲 */
timeline-trigger-activation-range:
  contain,
  entry 0% exit 50%;

/* グローバル値 */
timeline-trigger-activation-range: inherit;
timeline-trigger-activation-range: initial;
timeline-trigger-activation-range: revert;
timeline-trigger-activation-range: revert-layer;
timeline-trigger-activation-range: unset;
```

### 値

このプロパティは、アニメーション範囲をカンマで区切ったリストとして指定します。それぞれのアニメーション範囲は、{{cssxref("timeline-trigger-activation-range-start")}} 値と、必要に応じて {{cssxref("timeline-trigger-activation-range-end")}} 値で指定します。

- `<'timeline-trigger-activation-range-start'>`
  - : {{cssxref("timeline-trigger-activation-range-start")}} を表す、キーワード `normal`、{{cssxref("length-percentage")}}、{{cssxref("timeline-range-name")}}、または `<timeline-range-name>` の後に `<length-percentage>` を続けた値です。`<timeline-range-name>` を `<length-percentage>` なしで設定した場合、`<length-percentage>` はデフォルトで `0%` になります。
- `<'timeline-trigger-activation-range-end'>`
  - : {{cssxref("timeline-trigger-activation-range-end")}} を表す、キーワード `normal`、`<length-percentage>`、`<timeline-range-name>`、または `<timeline-range-name>` の後に `<length-percentage>` を続けた値です。`<timeline-range-name>` を `<length-percentage>` なしで設定した場合、`<length-percentage>` はデフォルトで `100%` になります。

パーセント値は、名前付きタイムライン範囲が指定されている場合はその長さを基準とし、指定されていない場合は `normal` が表すタイムラインを基準とします。

## 解説

`timeline-trigger-activation-range` プロパティを使うと、トリガーの有効化範囲の開始位置、または開始位置と終了位置を明示的に指定できます。このプロパティでは、{{cssxref("timeline-trigger-activation-range-start")}} と {{cssxref("timeline-trigger-activation-range-end")}} の両方を 1 つの宣言で設定し、それぞれにタイムライン範囲、オフセット、またはその両方を指定します。開始側と終了側のオフセットは、どちらも各範囲の開始位置から測定されます。`timeline-trigger-activation-range-start` 値だけを指定した場合、`timeline-trigger-activation-range-end` 値はデフォルトで `normal` になります。`normal` は、{{cssxref("timeline-trigger-source")}} 値に応じて `contain 100%` または `scroll 100%` になります。

トリガーの有効化範囲は、関連付けられたスクロールポート上で、[CSS スクロールトリガーアニメーション](/ja/docs/Web/CSS/Guides/Animation_triggers/Using_scroll-triggered_animations)のトリガーが有効になる範囲です。追跡対象の要素が有効化範囲に入ると有効になり、作動範囲から出ると無効になります。

デフォルト値は `normal` で、有効化範囲をデフォルトの名前付き範囲に設定します。デフォルトの名前付き範囲は {{cssxref("timeline-trigger-source")}} によって異なります。[ビュー進行タイムライン](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines#ビュー進行タイムライン)では `cover` と同等で、[スクロール進行タイムライン](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines#スクロール進行タイムライン)では `scroll` と同等です。デフォルトのオフセット値は、有効化開始位置では `0%`、有効化終了位置では `100%` です。したがって、`normal` は `cover 0% cover 100%` または `scroll 0% scroll 100%` として解決されます。

その他の `timeline-trigger-activation-range` 値を使うと、次のものを設定できます。

- `normal` 範囲からの開始側と終了側のオフセット
  - : `<length>` または `<percentage>` 値で、`normal` タイムラインの開始位置からのオフセットを指定します。このタイムラインは、`view()` 進行タイムラインソースの場合は [`cover`](/ja/docs/Web/CSS/Reference/Values/timeline-range-name#cover)、`scroll()` 進行タイムラインソースの場合は [`scroll`](/ja/docs/Web/CSS/Reference/Values/timeline-range-name#scroll) がデフォルトです。負の値を指定すると開始位置と終了位置が外側にずれ、有効化範囲が長くなります。正の値を指定すると開始位置と終了位置が内側にずれ、有効化範囲が短くなります。
- 特定の名前付き範囲
  - : `<timeline-range-name>` 値をオフセットなしで設定した場合、開始位置のオフセットはデフォルトで `0%`、終了位置のオフセットは `100%` になります。名前付きタイムライン範囲には `cover`、`contain`、`entry`、`exit`、`entry-crossing`、`exit-crossing`、`scroll` があります。[タイムライン範囲名の理解](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timeline_range_names)を参照してください。
- 特定の名前付き範囲からのオフセット
  - : 開始位置または終了位置に `<timeline-range-name>` と `<length>` または `<percentage>` 値の両方を指定すると、値は名前付き範囲の開始位置からの長さまたはパーセント値のオフセットになります。パーセント値は、指定した名前付き範囲全体の長さを基準とします。[パーセント値を使用したインセットの設定](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timeline_insets#パーセント値を使用したインセットの設定)を参照してください。

`timeline-trigger-activation-range` 値の各要素では、`<timeline-range-name>` 値を `<length>` または `<percentage>` オフセットより前に指定する必要があります。次の例では、`timeline-trigger-activation-range-start` に `contain` が設定され、`timeline-trigger-activation-range-end` に `50%` が設定されるように見えるかもしれませんが、そうではありません。実際には、`timeline-trigger-activation-range-start` に `contain 50%` が設定され、`timeline-trigger-activation-range-end` はデフォルトの `normal` になります。

```css
timeline-trigger-activation-range: contain 50%;
```

`timeline-trigger-activation-range-start` を `contain` に、`timeline-trigger-activation-range-end` を `50%` に設定するには、デフォルトの開始オフセットである `0%` を明示的に指定します。

```css
timeline-trigger-activation-range: contain 0% 50%;
```

デフォルトでは、作動範囲は有効化範囲と同じです。作動範囲を有効化範囲より長くするには、{{cssxref("timeline-trigger-active-range-start")}} プロパティと {{cssxref("timeline-trigger-active-range-end")}} プロパティ、または {{cssxref("timeline-trigger-active-range")}} 一括指定を使います。狭い有効化範囲内でアニメーションをトリガーしつつ、より広い範囲でトリガーを作動状態に保ちたい場合に、作動範囲を有効化範囲より長くすると便利です。

`timeline-trigger-activation-range` プロパティは、{{cssxref("timeline-trigger-name")}}、{{cssxref("timeline-trigger-source")}}、{{cssxref("timeline-trigger-active-range")}} プロパティとともに、{{cssxref("timeline-trigger")}} 一括指定でも設定できます。

### `timeline-trigger-activation-range` の明示値とデフォルト値

明示値とデフォルト値について、`timeline-trigger-activation-range` は {{cssxref("animation-range")}} プロパティとまったく同じように動作します。詳しくは次を参照してください。

- [2 つの値で範囲の開始と終了を明示的に定義する](/ja/docs/Web/CSS/Reference/Properties/animation-range#範囲の開始と終了を明示的に_2_つの値で定義)
- [範囲の開始を定義し、終了をデフォルトにする](/ja/docs/Web/CSS/Reference/Properties/animation-range#範囲開始点とデフォルトの範囲終了点)

### 複数の範囲の指定

カンマ区切りで複数の値を `timeline-trigger-activation-range` 宣言に指定すると、それぞれの値は {{cssxref("timeline-trigger-name")}} プロパティに名前が現れる順に、タイムライントリガーに適用されます。トリガーの数と `timeline-trigger-activation-range` プロパティ値の数が一致しない場合、[アニメーションプロパティに複数の値を指定する](/ja/docs/Web/CSS/Guides/Animations/Using#複数のアニメーションプロパティ値の設定)場合と同様に適用されます。

- `timeline-trigger-activation-range` 値の数が `timeline-trigger-name` 値の数を超える場合、余分な範囲値は破棄されます。
- トリガー名の数が範囲の数を超える場合、すべての `timeline-trigger-name` 値に `timeline-trigger-activation-range` 値が設定されるまで、`timeline-trigger-activation-range` 値が繰り返し適用されます。
- `timeline-trigger-name` 値を複数設定し、`timeline-trigger-activation-range` 値を 1 つだけ設定した場合、その `timeline-trigger-activation-range` はすべての `timeline-trigger-name` に適用されます。

## 公式定義

{{cssinfo}}

## 形式文法

{{csssyntax}}

## 例

### 基本的な使い方

この例では、`timeline-trigger-activation-range` に独自の値を設定し、スクロールトリガーアニメーションのトリガーの有効化範囲を内側にずらします。

#### HTML

マークアップには 2 つの {{htmlelement("div")}} 要素が含まれます。1 つはアニメーションさせる要素、もう 1 つはトリガーを作成する要素です。また、ページをスクロールできるようにテキストコンテンツも含めます。簡潔にするため、テキストコンテンツは省略しています。

```html
<div class="animated">アニメーション対象</div>

...

<div class="trigger">トリガーを作成</div>

...
```

```html hidden live-sample___basic-example live-sample___compare-multiple-values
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

`.animated` 要素の {{cssxref("position")}} を `fixed` に設定し、スクロールポートの左上付近に配置します。これにより、アニメーションの開始と停止を確認できます。

```css hidden live-sample___basic-example live-sample___compare-multiple-values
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

```css live-sample___basic-example live-sample___compare-multiple-values
.animated {
  position: fixed;
  top: 25px;
  left: 25px;
}
```

次に、`rotate` アニメーションの {{cssxref("@keyframes")}} を定義します。

```css live-sample___basic-example live-sample___compare-multiple-values
@keyframes rotate {
  from {
    rotate: 0deg;
  }

  to {
    rotate: 360deg;
  }
}
```

{{cssxref("animation")}} 一括指定を使って、`.animated` 要素に `rotate` アニメーションを適用します。トリガーが関連付けられていない場合、要素はページの読み込み時にアニメーションを開始します。`animation-trigger` プロパティによって、これをトリガーアニメーションにします。この値は `--t` の `timeline-trigger-name` を参照し、2 つの `<animation-action>` 値 `play` と `pause` を指定します。これにより、有効化時にアニメーションが再生され、無効化時に一時停止します。

```css live-sample___basic-example
.animated {
  animation: rotate 3s infinite linear;
  animation-trigger: --t play pause;
}
```

`.trigger` 要素は、次のプロパティを使って `.animated` 要素のトリガーを作成します。

- `--t` 値の {{cssxref("timeline-trigger-name")}}。これは `.animated` 要素の `animation-trigger` プロパティ値で参照する識別子と同じであり、両者を関連付けます。
- [`view()`](/ja/docs/Web/CSS/Reference/Properties/animation-timeline/view) 値の {{cssxref("timeline-trigger-source")}}。これにより、タイムライントリガーはビュー進行タイムラインとなり、最も近いスクロール可能な祖先要素がタイムライントリガーを提供します。
- `timeline-trigger-activation-range` を `entry 50% exit 50%` に設定します。`entry` 範囲は、トリガー要素がスクロールポートに入り始めてから完全に入るまでです。一方、`exit` 範囲は、トリガー要素がスクロールポートから出始めてから完全に出るまでです。この値では、トリガーの有効化範囲の開始位置を `entry` 範囲の `50%` の位置に、終了位置を `exit` 範囲の `50%` の位置に設定します。

```css live-sample___basic-example
.trigger {
  timeline-trigger-name: --t;
  timeline-trigger-source: view();
  timeline-trigger-activation-range: entry 50% exit 50%;
}
```

#### 結果

{{EmbedLiveSample("basic-example", "100%", "240")}}

コンテンツを上下にスクロールしてみてください。追跡対象の `.trigger` 要素の `50%` がどちらの方向からでもスクロールポートに入るとアニメーションが再生され、トリガー要素の `50%` がどちらかの端からスクロールポートの外に出ると一時停止します。

### 複数の範囲値の比較

この例は、異なる有効化範囲を選択して効果を比較できる点を除き、前の例と同じです。

前の例と同じマークアップに、`timeline-trigger-activation-range` 値を変更するための {{htmlelement("select")}} 要素を追加しています。新しい値を選択すると、JavaScript を使ってトリガー要素に適用します。簡潔にするため、HTML と JavaScript は省略しています。

```html hidden live-sample___compare-multiple-values
<form>
  <label for="range-select">有効化範囲を選択</label>
  <select id="range-select">
    <optgroup label="開始値">
      <option>40%</option>
      <option>200px</option>
      <option>contain</option>
      <option selected>cover</option>
      <option>entry</option>
      <option>exit 50%</option>
      <option>contain 150px</option>
    </optgroup>
    <optgroup label="開始値と終了値">
      <option>20% 80%</option>
      <option>entry exit</option>
      <option>normal 20%</option>
      <option>20% normal</option>
      <option>contain contain 40%</option>
      <option>200px exit 300px</option>
      <option>entry 10% 90%</option>
      <option>entry 0% exit 50%</option>
      <option>contain 100px contain 90%</option>
    </optgroup>
  </select>
</form>
```

```js hidden live-sample___compare-multiple-values
const selectElem = document.querySelector("select");
const triggerElem = document.querySelector(".trigger");

selectElem.addEventListener("change", () => {
  triggerElem.style.timelineTriggerActivationRange = selectElem.value;
});
```

#### CSS

CSS は、`timeline-trigger-activation-range` 値を省略している点を除き前の例と同じです。そのため、範囲値を選択するまでは範囲がデフォルトの `normal` になります。この場合、`normal` は `cover 0% cover 100%` です。

```css hidden live-sample___compare-multiple-values
form {
  width: 250px;
  padding: 5px;
  border: 2px solid black;
  background: white;
  position: fixed;
  top: 0;
  right: 0;
}

label,
select {
  font-size: 1rem;
}

select {
  padding: 5px;
  margin-top: 5px;
  width: 100%;
}
```

```css live-sample___compare-multiple-values
.animated {
  animation: rotate 3s infinite linear;
  animation-trigger: --t play pause;
}

.trigger {
  timeline-trigger-name: --t;
  timeline-trigger-source: view();
}
```

```css hidden live-sample___basic-example live-sample___compare-multiple-values
@supports not (timeline-trigger-activation-range: entry 50% exit 50%) {
  body::before {
    content: "このブラウザーは timeline-trigger-activation-range プロパティに対応していません。";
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

{{EmbedLiveSample("compare-multiple-values", "100%", "240")}}

異なる範囲値を選択してから、追跡対象の要素をスクロールポート内で上下にスクロールしてみてください。アニメーション対象の要素がどの位置で回転を開始、停止するか確認できます。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{cssxref("animation-trigger")}}
- {{cssxref("timeline-trigger-name")}}、{{cssxref("timeline-trigger-source")}}、{{cssxref("timeline-trigger-active-range")}}
- {{cssxref("timeline-trigger")}} 一括指定プロパティ
- {{cssxref("trigger-scope")}}
- {{cssxref("animation-action")}} データ型
- [CSS スクロールトリガーアニメーションの使用](/ja/docs/Web/CSS/Guides/Animation_triggers/Using_scroll-triggered_animations)
- [CSS アニメーショントリガー](/ja/docs/Web/CSS/Guides/Animation_triggers) モジュール
- [CSS アニメーション](/ja/docs/Web/CSS/Guides/Animations) モジュール

---
title: "`trigger-scope` プロパティ"
short-title: trigger-scope
slug: Web/CSS/Reference/Properties/trigger-scope
l10n:
  sourceCommit: 1a2a5b56a689b441ebf3be91b90f15746c5a5a01
---

{{SeeCompatTable}}

**`trigger-scope`** は [CSS](/ja/docs/Web/CSS) のプロパティで、[スクロールトリガーアニメーション](/ja/docs/Web/CSS/Guides/Animation_triggers/Using_scroll-triggered_animations)のトリガー名のスコープを文書のサブツリーに制限できます。

## 構文

```css
/* キーワード */
trigger-scope: none;
trigger-scope: all;

/* <dashed-ident> */
trigger-scope: --my-trigger;

/* 複数の値 */
trigger-scope: --my-trigger, --another-trigger;

/* グローバル値 */
trigger-scope: inherit;
trigger-scope: initial;
trigger-scope: revert;
trigger-scope: revert-layer;
trigger-scope: unset;
```

### 値

`none`、`all`、またはカンマ区切りの {{cssxref("dashed-ident")}} 値のリストで指定します。

- `none`
  - : トリガースコープを設定しません。これがデフォルト値です。
- `all`
  - : サブツリー内で設定された `timeline-trigger-name` 値を、同じサブツリー内のアニメーション要素にのみ関連付けるようにスコープを設定します。
- {{cssxref("dashed-ident")}}
  - : トリガー名です。指定された `timeline-trigger-name` 値をサブツリー内で設定した場合、同じサブツリー内のアニメーション要素にのみ関連付けるようにスコープを設定します。

## 解説

`trigger-scope` プロパティは、[スクロールトリガーアニメーション](/ja/docs/Web/CSS/Guides/Animation_triggers/Using_scroll-triggered_animations)において、トリガーのスコープを特定の要素サブツリーに制限するために使用します。

{{cssxref("timeline-trigger-name")}} プロパティで定義されるトリガー名は、デフォルトではグローバルです。アニメーション要素が {{cssxref("animation-trigger")}} プロパティを介してトリガー名に関連付けられる場合、ブラウザーは次の手順でトリガー要素を決定します。

1. アニメーション要素の祖先ツリーをたどり、`animation-trigger` プロパティ値で参照される名前と一致する `timeline-trigger-name` が設定された祖先を探します。アニメーション要素自身もトリガーである場合、ただちに見つかります。
2. 適切な祖先トリガーが見つからない場合、その `timeline-trigger-name` 値を持つ HTML ソース順で最後の要素を使用します。
3. DOM 内のどこにもその `timeline-trigger-name` 値を持つ要素が見つからない場合、アニメーション要素はスクロールトリガーされません。関連付けられるタイムラインがないため、アニメーションは発生しません。

複数の要素が同じトリガー名でトリガーを定義する場合、文書ツリー内で最後の要素だけが、`animation-trigger` プロパティでそのトリガー名を参照するアニメーション要素のトリガーとして使用されます。これは望ましくない動作である可能性があります。

`trigger-scope` プロパティは、トリガー名のスコープを文書のサブツリーに制限することで、この問題を解決できます。つまり、トリガーは同じサブツリー内の要素からのみ見え、サブツリー外の要素には影響しません。要素に `trigger-scope` を設定し、その要素または子孫要素がトリガーとして定義されている場合、アニメーション要素は同じサブツリー内にある場合にのみ、それらのトリガーに関連付けられます。

スコープに含まれるトリガー名は、設定された `trigger-scope` の値によって決まります。

- `trigger-scope: all` は、すべてのトリガー名をスコープに含めます。
- `trigger-scope: --my-trigger, --another-trigger` は、`--my-trigger` および/または `--another-trigger` という名前を持つトリガーだけをスコープに含めます。
- `trigger-scope: none` は、要素にトリガースコープを設定しません。

## 公式定義

{{cssinfo}}

## 形式文法

{{csssyntax}}

## 例

### 基本的な使い方

この例では、`trigger-scope` プロパティを使用して `animation-trigger-name` のスコープを制限する方法を示します。

#### HTML

それぞれに `.animated` 要素と `.trigger` 要素という 2 個の {{htmlelement("div")}} 要素を含む {{htmlelement("section")}} 要素を 3 個記述します。

簡潔にするため、`trigger-scope` プロパティを有効または無効にする[チェックボックス](/ja/docs/Web/HTML/Reference/Elements/input/checkbox)の切り替えを含む HTML の大部分は非表示にしています。

```html
<section id="one">
  <div class="animated"></div>
  ...
  <div class="trigger">最初のアニメーションのトリガー</div>
  ...
</section>
<section id="two">
  <div class="animated"></div>
  ...
  <div class="trigger">2 番目のアニメーションのトリガー</div>
  ...
</section>
<section id="three">
  <div class="animated"></div>
  ...
  <div class="trigger">3 番目のアニメーションのトリガー</div>
  ...
</section>
```

```html hidden live-sample___trigger-scope
<section id="one">
  <div class="animated"></div>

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

  <div class="trigger">最初のアニメーションのトリガー</div>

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
</section>
<section id="two">
  <div class="animated"></div>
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

  <div class="trigger">2 番目のアニメーションのトリガー</div>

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
</section>
<section id="three">
  <div class="animated"></div>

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

  <div class="trigger">3 番目のアニメーションのトリガー</div>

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
</section>
<label for="trigger-scope"
  ><code>trigger-scope</code> を <code>none</code> に設定
  <input id="trigger-scope" type="checkbox" />
</label>
```

#### CSS

3 個の {{cssxref("@keyframes")}} アニメーションを定義します。それぞれが異なる `.animated` 要素に適用されます。

```css live-sample___trigger-scope
@keyframes fade-in {
  from {
    opacity: 1;
  }

  to {
    opacity: 0;
  }
}

@keyframes color-cycle {
  from {
    background: red;
    scale: 1;
  }

  to {
    background: blue;
    scale: 2;
  }
}

@keyframes move-up-down {
  25% {
    translate: 0 -20px;
  }

  75% {
    translate: 0 20px;
  }
}
```

```css hidden live-sample___trigger-scope
body {
  width: 60%;
  margin: 0 auto;
  font-size: 1.3rem;
  font-family: "Helvetica", "Arial";
}

p {
  line-height: 1.5;
}

section {
  background: #eeeeee;
  padding: 10px 20px;
  margin-top: 20px;
}

.animated {
  width: 50px;
  height: 50px;
  background: red;
  border: 5px solid black;
}

label {
  position: fixed;
  bottom: 2px;
  right: 2px;
  padding: 5px;
  border: 2px solid black;
  background: white;
}
```

アニメーション要素の {{cssxref("position")}} は `fixed` に設定され、スクロールポートの上部近くに配置されるため、常に表示されたままになります。

各アニメーション要素は同じ `animation-trigger` 値を持ちます。`timeline-trigger-name` が `--t` のトリガーによってアニメーションがトリガーされ、トリガーが有効になると再生し、トリガーが無効になるとリセットします。

```css live-sample___trigger-scope
.animated {
  position: fixed;
  top: 10px;
  animation-trigger: --t play reset;
}
```

一括指定の {{cssxref("animation")}} を使用して、各 `.animated` 要素に異なる {{cssxref("animation-name")}} を設定します。また、互いに重ならないようにそれぞれ異なる {{cssxref("left")}} 値も設定します。

```css live-sample___trigger-scope
#one .animated {
  animation: fade-in 1s infinite alternate ease-in;
  left: 10px;
}

#two .animated {
  animation: color-cycle 1s infinite alternate linear;
  left: 110px;
}

#three .animated {
  animation: move-up-down 2s infinite linear;
  left: 210px;
}
```

`.trigger` 要素には、同じ識別子 `--t` を参照する {{cssxref("timeline-trigger-name")}} 値と、`view()` の {{cssxref("timeline-trigger-source")}} を設定して、`.animated` 要素のトリガーとして定義します。{{cssxref("timeline-trigger-activation-range")}} を `contain` に設定し、{{cssxref("timeline-trigger-active-range")}} はデフォルトの同じ値を使用します。その結果、有効化と無効化はトリガーがまだ表示されている間に発生します。また、本文と区別しやすくする簡単なスタイルも設定します。

```css live-sample___trigger-scope
.trigger {
  timeline-trigger-name: --t;
  timeline-trigger-source: view();
  timeline-trigger-activation-range: contain;

  padding: 10px;
  border: 2px solid black;
  background: black;
  color: white;
}
```

最後に、{{htmlelement("section")}} 要素の `trigger-scope` を `all` に設定します。これにより、`--t` という名前の各トリガーの効果を、その `<section>` 祖先要素に限定します。

```css live-sample___trigger-scope
section {
  trigger-scope: all;
}
```

```css hidden live-sample___trigger-scope
:has(:checked) section {
  trigger-scope: none;
}

@supports not (trigger-scope: all) {
  body::before {
    content: "このブラウザーは trigger-scope プロパティに対応していません。";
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

{{embedlivesample("trigger-scope", "100%", 400)}}

例を下へスクロールしてください。一度に 1 つの正方形がアニメーションします。これは、各正方形が、同じスコープ（同じ `<section>`）内にあるトリガー要素がスクロールポートに表示されている場合にのみアニメーションするためです。3 つのトリガーは同じトリガー名を共有していますが、各 `.animated` 要素のアニメーションは異なるトリガーによって発生します。

チェックボックスを選択して、`<section>` 要素から `trigger-scope: all` を削除してください。再びコンテンツをスクロールします。3 番目の `.trigger` がスクロールポートに表示されるまでは正方形はアニメーションせず、表示されるとすべての正方形が同時にアニメーションを開始します。スコープが削除されるため、各 `.animated` 要素のアニメーションは、`timeline-trigger-name` が `--t` の最後の要素によって有効化および無効化されます。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{cssxref("animation-trigger")}}
- {{cssxref("timeline-trigger-name")}}、{{cssxref("timeline-trigger-source")}}、{{cssxref("timeline-trigger-activation-range")}}、{{cssxref("timeline-trigger-active-range")}}
- {{cssxref("timeline-trigger")}} 一括指定プロパティ
- {{cssxref("animation-action")}} 型
- [CSS スクロールトリガーアニメーションの使用](/ja/docs/Web/CSS/Guides/Animation_triggers/Using_scroll-triggered_animations)
- [CSS アニメーショントリガー](/ja/docs/Web/CSS/Guides/Animation_triggers)モジュール
- [CSS アニメーション](/ja/docs/Web/CSS/Guides/Animations)モジュール

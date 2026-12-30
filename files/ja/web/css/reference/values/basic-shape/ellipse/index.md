---
title: "`ellipse()` 関数"
short-title: ellipse()
slug: Web/CSS/Reference/Values/basic-shape/ellipse
l10n:
  sourceCommit: 30e0adab23668217555b7ed37df7e6e61b002bf3
---

**`ellipse()`** は、半径と位置を使って楕円を定義する [CSS](/ja/docs/Web/CSS) の[関数](/ja/docs/Web/CSS/Reference/Values/Functions)で、{{cssxref("basic-shape")}} [データ型](/ja/docs/Web/CSS/Reference/Values/Data_types)の一つです。

{{InteractiveExample("CSS デモ: ellipse()")}}

```css interactive-example-choice
clip-path: ellipse(20px 50px);
```

```css interactive-example-choice
clip-path: ellipse(4rem 50% at right center);
```

```css interactive-example-choice
clip-path: ellipse(closest-side closest-side at 5rem 6rem);
```

```css interactive-example-choice
clip-path: ellipse(closest-side farthest-side);
```

```css interactive-example-choice
clip-path: ellipse(closest-corner closest-corner at 25% 25%);
```

```css interactive-example-choice
clip-path: ellipse(closest-side closest-corner at 25% 25%);
```

```css interactive-example-choice
clip-path: ellipse(closest-side farthest-corner at 25% 25%);
```

```html interactive-example
<section class="default-example" id="default-example">
  <div class="transition-all" id="example-element"></div>
</section>
```

```css interactive-example
#default-example {
  background: #ffee99;
}

#example-element {
  background: linear-gradient(to bottom right, #ff5522, #0055ff);
  width: 100%;
  height: 100%;
}
```

## 構文

```css
shape-outside: ellipse(40% 50% at left);
shape-outside: ellipse(closest-side farthest-side at 30%);
border-shape: ellipse(50% 40%);
```

楕円は円を押しつぶしたような形です。そのため `ellipse()` は {{cssxref("basic-shape/circle","circle()")}} とよく似た動作をしますが、x 方向と y 方向の 2 つの半径を指定する必要があります。

### 値

- `<shape-radius>`
  - : x 方向と y 方向の 2 つの半径で、この順に指定します。値は {{cssxref("length")}}、{{cssxref("percentage")}}、または次のキーワード値のいずれかです。
    - `closest-side`
      - : 指定された半径の方向において、楕円の中心から参照ボックスの最も近い辺までの距離を半径とし、楕円の境界がその辺に接するようにします。
    - `farthest-side`
      - : 指定された半径の方向において、楕円の中心から参照ボックスの最も遠い辺までの距離を半径とし、楕円の境界がその辺に接するようにします。
    - `closest-corner`
      - : 指定された半径の方向において、楕円の中心から参照ボックスの最も近い角までの距離を半径とします。
    - `farthest-corner`
      - : 指定された半径の方向において、楕円の中心から参照ボックスの最も遠い角までの距離を半径とします。

- `<position>`
  - : 楕円の中心位置を指定します。値には {{cssxref("length")}}、{{cssxref("percentage")}}、または `left` のような値を指定できます。省略した場合のデフォルト値は `center` です。

## 形式文法

{{csssyntax}}

## 例

### 基本的な ellipse() の例

この例では、水平方向の半径が 40%、垂直方向の半径が 50%、位置が左の楕円を示しています。これは、楕円の中心がボックスの左端にあることを意味しており、テキストを回り込ませるための半楕円の形になります。
以下のコードブロックの "Play" をクリックしてこれらの値を変更すると、楕円の変化を確認できます。

```html-nolint live-sample___ellipse
<div class="box">
  <div class="shape"></div>
  <p>
    1782 年 11 月のある夜、伝えられるところによれば、フランスの小さな町アノネーで 2 人の兄弟が冬の暖炉のそばに座り、炉から立ち上る灰色の煙の渦が広い煙突をくねくねと登っていくのを見ていた。2 人の名前はステファンおよびジョセフ・モンゴルフィエ、職業は紙漉き職人で、思慮深く、あらゆる科学的知識や新しい発見に深い関心を持っていた。それが記念すべき夜であったことを証明するように、その夜以前にも、何億人もの人々が、その事実から特別なインスピレーションを得ることなく、焚き火の煙が立ち昇るのを眺めていた。
  </p>
</div>
```

```css live-sample___ellipse
body {
  font: 1.2em / 1.5 sans-serif;
}
.shape {
  float: left;
  shape-outside: ellipse(40% 50% at left);
  margin: 20px;
  width: 100px;
  height: 200px;
}
```

{{EmbedLiveSample("ellipse", "", "300px")}}

### closest-side / farthest-side の値の使用

キーワード値の `closest-side` と `farthest-side` は、浮動要素の参照ボックスの大きさに基づいて、素早く楕円を作成するのに便利です。

```html-nolint live-sample___ellipse-keywords
<div class="box">
  <div class="shape"></div>
  <p>
    1782 年 11 月のある夜、伝えられるところによれば、フランスの小さな町アノネーで 2 人の兄弟が冬の暖炉のそばに座り、炉から立ち上る灰色の煙の渦が広い煙突をくねくねと登っていくのを見ていた。2 人の名前はステファンおよびジョセフ・モンゴルフィエ、職業は紙漉き職人で、思慮深く、あらゆる科学的知識や新しい発見に深い関心を持っていた。それが記念すべき夜であったことを証明するように、その夜以前にも、何億人もの人々が、その事実から特別なインスピレーションを得ることなく、焚き火の煙が立ち昇るのを眺めていた。
  </p>
</div>
```

```css live-sample___ellipse-keywords
body {
  font: 1.2em / 1.5 sans-serif;
}
.shape {
  float: left;
  shape-outside: ellipse(closest-side farthest-side at 30%);
  margin: 20px;
  width: 100px;
  height: 140px;
}
```

{{EmbedLiveSample("ellipse-keywords", "", "300px")}}

### 半径キーワードのインタラクティブな例

この例では、x 方向と y 方向の半径それぞれに 4 つの `<shape-radius>` キーワードから別々に選び、楕円の中心位置を動かしたときの効果を試すことができます。

`closest-corner` と `farthest-corner` は `ellipse()` に最近追加された値であるため、スクリプトは有効にする前に {{domxref("CSS.supports_static", "CSS.supports()")}} で各キーワードの対応状況をテストします。
ブラウザーがまだ対応していないキーワードは、どちらのドロップダウンでも無効になり、「未対応」と表示されます。

#### HTML

HTML ではまず、x 方向と y 方向の半径のキーワードを選択し、楕円を表示する位置を設定するコントロールを定義します。続いて、コントロールの値で選択された {{cssxref("clip-path")}} を表示する {{htmlelement("pre")}} 要素を置きます。
その後、未対応の半径キーワードを示すための `#support-note` 要素を用意します。

```html live-sample___ellipse-keywords-interactive
<div class="controls">
  <div class="controls-row">
    <label>
      x 方向の半径:
      <select id="radius-x-keyword">
        <option value="closest-side">closest-side</option>
        <option value="closest-corner">closest-corner</option>
        <option value="farthest-side">farthest-side</option>
        <option value="farthest-corner" selected>farthest-corner</option>
      </select>
    </label>
    <label>
      y 方向の半径:
      <select id="radius-y-keyword">
        <option value="closest-side">closest-side</option>
        <option value="closest-corner">closest-corner</option>
        <option value="farthest-side" selected>farthest-side</option>
        <option value="farthest-corner">farthest-corner</option>
      </select>
    </label>
  </div>
  <div class="controls-row">
    <label>
      X 座標:
      <input type="range" id="pos-x" min="0" max="200" value="120" />
    </label>
    <label>
      Y 座標:
      <input type="range" id="pos-y" min="0" max="120" value="40" />
    </label>
  </div>
</div>

<pre id="declaration"></pre>

<p id="support-note"></p>
```

HTML では次に、楕円、参照ボックス、中心マーカーの描画に使う複数の {{htmlelement("div")}} 要素を定義します。
特に重要なのは参照ボックス (`#refbox`) と、その中に含まれる `.fill` 要素です。これらが描画するグラデーションを定義します（次の CSS の節で説明します）。
JavaScript では参照ボックスに `clipPath` を設定し、グラデーションを楕円形に切り抜きます。

```html live-sample___ellipse-keywords-interactive
<div class="canvas">
  <div class="refbox" id="refbox">
    <div class="fill"></div>
  </div>
  <div class="outline"></div>
  <div class="center-marker" id="center-marker"></div>
</div>
```

`.outline` と `.center-marker` は、参照ボックスと切り抜きに使う楕円の中心を見やすくするためのもので、これらがなければ見えません。
`.outline` 要素は `#refbox` の後にマークアップする必要があります。これは自身がクリップされないため、参照ボックスの後に描画することで、楕円が参照ボックスをはみ出す場合も、破線の境界線が常に `.fill` のグラデーションの上に表示されます。

#### CSS

キャンバス、参照ボックス、塗りつぶし要素の CSS を以下に示します。
`.fill` は参照ボックスからはみ出し、キャンバスの大部分を覆うグラデーションを定義します。
このグラデーションを `ellipse()` で切り抜きます（JavaScript コードで CSS の `clip-path` を動的に設定します）。

```css live-sample___ellipse-keywords-interactive
.canvas {
  position: relative;
  width: 640px;
  height: 480px;
  overflow: hidden;
  border: 1px solid #888888;
}

.refbox {
  position: absolute;
  top: 180px;
  left: 220px;
  width: 200px;
  height: 120px;
  box-sizing: border-box;
}

.fill {
  position: absolute;
  inset: -240px;
  background: linear-gradient(to bottom right, #ff5522, #0055ff);
}
```

コントロールやその他の要素の CSS は `ellipse()` 関数を理解するのに必要ないため、省略しています。
興味があれば、サンプルのプレイグラウンドで確認できます。

```css live-sample___ellipse-keywords-interactive hidden
body {
  display: flex;
  flex-direction: column;
  gap: 20px;
  align-items: flex-start;
}

.controls {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.controls-row {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
  align-items: center;
}
```

```css live-sample___ellipse-keywords-interactive hidden
.outline {
  position: absolute;
  top: 180px;
  left: 220px;
  width: 200px;
  height: 120px;
  box-sizing: border-box;
}

.outline {
  border: 3px dashed #e6007a;
  pointer-events: none;
}

.center-marker {
  position: absolute;
  width: 10px;
  height: 10px;
  border-radius: 50%;
  background: white;
  border: 2px solid black;
  transform: translate(-50%, -50%);
  pointer-events: none;
}

#declaration {
  margin: 0;
}

#support-note {
  margin: 0;
  color: #b3001b;
}
```

#### JavaScript

最初に、この例で使用する各要素への参照を取得します。

```js live-sample___ellipse-keywords-interactive
const selectX = document.getElementById("radius-x-keyword");
const selectY = document.getElementById("radius-y-keyword");
const posX = document.getElementById("pos-x");
const posY = document.getElementById("pos-y");
const refbox = document.getElementById("refbox");
const declaration = document.getElementById("declaration");
const marker = document.getElementById("center-marker");
const supportNote = document.getElementById("support-note");
```

次に、各半径キーワードの対応状況をテストし、2 つのドロップダウン内の該当するオプションを有効化または無効化する `checkSupport()` 関数を定義します。
この関数では {{domxref("CSS.supports_static", "CSS.supports()")}} メソッドを使って、キーワードへの対応を確認します。

```js-nolint live-sample___ellipse-keywords-interactive
function checkSupport() {
  const unsupported = new Set();
  for (const option of selectX.options) {
    const test = `ellipse(${option.value} ${option.value} at 0px 0px)`;
    if (!CSS.supports("clip-path", test)) {
      unsupported.add(option.value);
    }
  }
  for (const select of [selectX, selectY]) {
    for (const option of select.options) {
      if (unsupported.has(option.value)) {
        option.disabled = true;
        option.textContent += "（未対応）";
      }
    }
    if (select.selectedOptions[0]?.disabled) {
      const firstSupported = [...select.options].find(
        (option) => !option.disabled,
      );
      if (firstSupported) {
        select.value = firstSupported.value;
      }
    }
  }
  if (unsupported.size > 0) {
    supportNote.textContent = `このブラウザーは次のキーワードに対応していません: ${[...unsupported].join(", ")}。`;
  }
}
```

次に、入力コントロールが変更されるたびに呼び出される `update()` 関数を定義します。
選択された x 方向と y 方向の半径キーワードおよび位置に基づいて参照ボックスの `clip-path` を設定し、中心マーカーをそれに合わせて移動します。

```js live-sample___ellipse-keywords-interactive
function update() {
  const xKeyword = selectX.value;
  const yKeyword = selectY.value;
  const x = Number(posX.value);
  const y = Number(posY.value);

  // clip-path の値を組み立てて参照ボックスに適用
  const value = `ellipse(${xKeyword} ${yKeyword} at ${x}px ${y}px)`;
  refbox.style.clipPath = value;

  // 表示する宣言テキストとマーカー位置を更新
  declaration.textContent = `clip-path: ${value};`;
  marker.style.left = `${refbox.offsetLeft + x}px`;
  marker.style.top = `${refbox.offsetTop + y}px`;
}

selectX.addEventListener("change", update);
selectY.addEventListener("change", update);
posX.addEventListener("input", update);
posY.addEventListener("input", update);
checkSupport();
update();
```

#### 結果

中心位置と各半径のキーワードを変更し、それぞれが及ぼす効果を確認してみてください。
参照ボックス、選択した x 方向と y 方向の半径キーワード、位置を使って切り抜く楕円を計算します。
この楕円は参照ボックスをはみ出すことがあります（例: `closest-corner` や `farthest-corner`）。`.fill` のグラデーションは参照ボックスより大きくしてあり、どれほどはみ出しても切り抜かれる楕円全体を覆います。

{{EmbedLiveSample("ellipse-keywords-interactive", "", "680px")}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- このデータ型を使用するプロパティ: {{cssxref("border-shape")}}, {{cssxref("clip-path")}}, {{cssxref("shape-outside")}}
- [基本シェイプのガイド](/ja/docs/Web/CSS/Guides/Shapes/Using_shape-outside)

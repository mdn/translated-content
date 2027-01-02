---
title: "`circle()` 関数"
short-title: circle()
slug: Web/CSS/Reference/Values/basic-shape/circle
l10n:
  sourceCommit: fd1c7246843187a9f7c126991d18be6feb829267
---

**`circle()`** は [CSS](/ja/docs/Web/CSS) の[関数](/ja/docs/Web/CSS/Reference/Values/Functions)で、半径と位置を使用して円を定義します。これは {{cssxref("basic-shape")}} データ型の一つです。

{{InteractiveExample("CSS デモ: circle()")}}

```css interactive-example-choice
clip-path: circle(50px);
```

```css interactive-example-choice
clip-path: circle(6rem at right center);
```

```css interactive-example-choice
clip-path: circle(10% at 2rem 90%);
```

```css interactive-example-choice
clip-path: circle(closest-side at 5rem 6rem);
```

```css interactive-example-choice
clip-path: circle(farthest-side);
```

```css interactive-example-choice
clip-path: circle(closest-corner at 70% 70%);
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

## 関連するプロパティ

この関数は、次の CSS プロパティの値として使用できます。

- {{cssxref("border-shape")}}
- {{cssxref("clip-path")}}
- {{cssxref("offset")}}
- {{cssxref("offset-path")}}
- {{cssxref("shape-outside")}}

## 構文

```css
shape-outside: circle(50%);
clip-path: circle(6rem at 12rem 8rem);
border-shape: circle(60%);
```

### 値

- `<shape-radius>`
  - : {{cssxref("length")}}、{{cssxref("percentage")}}、または次のキーワード値のいずれかです。
    - `closest-side`
      - : 円の中心から参照ボックスの最も近い辺までの長さを半径とし、円の境界線がその辺に接するようにします。
    - `farthest-side`
      - : 円の中心から参照ボックスの最も遠い辺までの長さを半径とし、円の境界線がその辺に接するようにします。
    - `closest-corner`
      - : 円の中心から参照ボックスの最も近い角までの長さを半径とし、円の境界線がその角を通るようにします。
    - `farthest-corner`
      - : 円の中心から参照ボックスの最も遠い角までの長さを半径とし、円の境界線がその角を通るようにします。

- `<position>`
  - : 円の中心を移動します。{{cssxref("length")}}、{{cssxref("percentage")}}、または `left` のような値のいずれかです。`<position>` の値は省略された場合、既定値は `center` になります。

## 形式文法

{{csssyntax}}

## 例

### 基本的な円

下の例では、{{cssxref("shape-outside")}} プロパティの値が `circle(50%)` となっており、浮動要素に円を定義して、テキストが回り込むようになっています。

```html-nolint live-sample___circle
<div class="box">
  <img
    alt="熱気球"
    src="https://mdn.github.io/shared-assets/images/examples/round-balloon.png" />
  <p>
    1782 年 11 月のある夜、伝えられるところによれば、フランスの小さな町アノネーで 2 人の兄弟が冬の暖炉のそばに座り、炉から立ち上る灰色の煙の渦が広い煙突をくねくねと登っていくのを見ていた。 2 人の名前はステファンおよびジョセフ・モンゴルフィエ、職業は紙漉き職人で、思慮深く、あらゆる科学的知識や新しい発見に深い関心を持っていた。それが記念すべき夜であったことを証明するように、その夜以前にも、何億人もの人々が、その事実から特別なインスピレーションを得ることなく、焚き火の煙が立ち昇るのを眺めていた。
  </p>
</div>
```

```css live-sample___circle
body {
  font: 1.2em / 1.5 sans-serif;
}
img {
  float: left;
  shape-outside: circle(50%);
}
```

{{EmbedLiveSample("circle", "", "300px")}}

### 円の半径キーワードのインタラクティブ例

この例では、4 つの `<shape-radius>` キーワードを使用したときに、円の中心点を移動するとどのような効果があるかを確認できます。

#### HTML

HTML では、まず半径キーワードを選択するコントロールと円を表示する位置を設定するコントロールを定義し、その後でコントロールの値で選択された {{cssxref("clip-path")}} を表示する {{htmlelement("pre")}} 要素を定義します。
その後、特定の半径キーワードが対応されていない場合を示す `#support-note` 要素を配置します。

```html live-sample___circle-keywords-interactive
<div class="controls">
  <div class="controls-row">
    <label>
      シェイプの半径:
      <select id="radius-keyword">
        <option value="closest-side">closest-side</option>
        <option value="closest-corner">closest-corner</option>
        <option value="farthest-side">farthest-side</option>
        <option value="farthest-corner" selected>farthest-corner</option>
      </select>
    </label>
  </div>
  <div class="controls-row">
    <label>
      位置 X:
      <input type="range" id="pos-x" min="0" max="200" value="120" />
    </label>
    <label>
      位置 Y:
      <input type="range" id="pos-y" min="0" max="120" value="40" />
    </label>
  </div>
</div>

<pre id="declaration"></pre>

<p id="support-note"></p>
```

続いて、円、参照ボックス、中心マーカーを描画するための複数の {{htmlelement("div")}} 要素を定義します。
最も重要な要素は、参照ボックス (`#refbox`) とその内側の `.fill` 要素です。これらは、描画されるグラデーションを定義します（次の CSS の節で説明します）。
JavaScript は参照ボックスに `clipPath` を設定し、グラデーションを円形に切り抜きます。

```html live-sample___circle-keywords-interactive
<div class="canvas">
  <div class="refbox" id="refbox">
    <div class="fill"></div>
  </div>
  <div class="outline"></div>
  <div class="center-marker" id="center-marker"></div>
</div>
```

`.outline` と `.center-marker` は、通常は不可視の参照ボックスと切り抜き円の中心を確認しやすくするために用意されています。
`.outline` 要素はマークアップ内で `#refbox` の後に配置する必要があります。これは切り抜かれないため、参照ボックスの後に描画することで、切り抜き円が参照ボックスを超えて広がっても、その破線の境界線が常に `.fill` グラデーションの上に描画されます。

#### CSS

キャンバス、参照ボックス、塗りつぶし要素の CSS を以下に示します。
`.fill` は参照ボックスを超えて広がるグラデーションを定義し、キャンバスの大部分を塗りつぶします。
これは `circle()` を使用して切り抜くグラデーションです（JavaScript コード内で CSS のクリップパスを動的に設定します）。

```css live-sample___circle-keywords-interactive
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

コントロールなどの要素の CSS は、`circle()` の仕組みを理解するために必要ないため、省略します。
興味のある読者は、例のプレイグラウンドで確認できます。

```css live-sample___circle-keywords-interactive hidden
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

```css live-sample___circle-keywords-interactive hidden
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

まず、この例で使用する各要素への参照を取得します。

```js live-sample___circle-keywords-interactive
const select = document.getElementById("radius-keyword");
const posX = document.getElementById("pos-x");
const posY = document.getElementById("pos-y");
const refbox = document.getElementById("refbox");
const declaration = document.getElementById("declaration");
const marker = document.getElementById("center-marker");
const supportNote = document.getElementById("support-note");
```

次に `checkSupport()` 関数を定義します。この関数は {{domxref("CSS.supports_static", "CSS.supports()")}} メソッドを使用して各半径キーワードを機能テストし、対応されていない機能のオプションを無効にします。

```js live-sample___circle-keywords-interactive
function checkSupport() {
  const unsupported = [];
  for (const option of select.options) {
    if (!CSS.supports("clip-path", `circle(${option.value} at 0px 0px)`)) {
      option.disabled = true;
      option.textContent += " (非対応)";
      unsupported.push(option.value);
    }
  }
  if (unsupported.length > 0) {
    supportNote.textContent = `このブラウザーは次に対応していません: ${unsupported.join(", ")}。`;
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
```

次に、入力コントロールが変更されたときに呼び出される `update()` 関数を定義します。
選択されたキーワードと位置に基づいて参照ボックスのクリップパスを設定し、それに合わせて中心マーカーを移動します。

```js live-sample___circle-keywords-interactive
function update() {
  const keyword = select.value;
  const x = Number(posX.value);
  const y = Number(posY.value);

  // クリップパスの値を構築し、参照ボックスに適用
  const value = `circle(${keyword} at ${x}px ${y}px)`;
  refbox.style.clipPath = value;

  // 表示する宣言テキストとマーカーの位置を更新
  declaration.textContent = `clip-path: ${value};`;
  marker.style.left = `${refbox.offsetLeft + x}px`;
  marker.style.top = `${refbox.offsetTop + y}px`;
}

select.addEventListener("change", update);
posX.addEventListener("input", update);
posY.addEventListener("input", update);
checkSupport();
update();
```

#### 結果

{{EmbedLiveSample("円の半径キーワードのインタラクティブ例", "", "640px")}}

円の中心の位置と半径キーワードを変更して、それぞれの相対的な効果を確認してください。
参照ボックスと、選択された半径キーワードおよび位置を使用して、クリップ円を計算します。
この円は参照ボックスを超えて広がることがあります（例えば `closest-corner` または `farthest-corner`）。`.fill` グラデーションは、どれだけ広がっても切り抜き円を常に完全に覆うように、参照ボックスより大きく設定されています。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{cssxref("basic-shape/ellipse", "ellipse()")}}
- {{cssxref("basic-shape")}} データ型
- [基本シェイプのガイド](/ja/docs/Web/CSS/Guides/Shapes/Using_shape-outside)
- [CSS シェイプ](/ja/docs/Web/CSS/Guides/Shapes)モジュール

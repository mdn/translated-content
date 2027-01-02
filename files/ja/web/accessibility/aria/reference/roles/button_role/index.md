---
title: "ARIA: button ロール"
short-title: button
slug: Web/Accessibility/ARIA/Reference/Roles/button_role
l10n:
  sourceCommit: 5af4f6e12c119ea0d809b35b3fa3266a0fbe4ef4
---

`button` ロールは、ユーザーがアクティブ化したときに応答するクリック可能な要素を示します。`role="button"` を追加すると、要素がボタンであることをスクリーンリーダーに伝えますが、クリックイベントやキーボード操作など、一般的なボタンの機能は提供しません。こうした機能は自分で追加できますが、通常は代わりに {{HTMLElement("button")}} または `type="button"` を指定した {{HTMLElement("input")}} を使用してください。

## 解説

`button` ロールは、スクリーンリーダーなどの支援技術に対して、要素をボタンとして識別します。ボタンは、フォームの送信、ダイアログを開くこと、操作の取り消し、新しいレコードの挿入、情報の表示などを実行するウィジェットです。`role="button"` を追加すると、その要素がボタンであることを支援技術に伝えますが、クリックイベントやキーボード操作など、一般的なボタンの機能は提供しません。こうした機能は自分で追加できますが、通常は代わりに {{HTMLElement("button")}} または `type="button"` を指定した {{HTMLElement("input")}} を使用してください。

`button` ロールは [`aria-pressed`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-pressed) 属性との組み合わせで、[トグルボタンを生成](#トグルボタン)するために使用することができます。

```html
<div id="saveChanges" tabindex="0" role="button" aria-pressed="false">
  変更を保存
</div>
```

上記の例ではフォーカス可能なボタンを作成していますが、ボタンの外観や機能を含めるには、 JavaScript と CSS が必要です。 {{HTMLElement("button")}} や {{HTMLElement("input")}} に `type="button"` を付けた要素を使用すると、これらの機能が既定で提供されます。

```html
<button type="button" id="saveChanges">変更を保存</button>
```

> [!NOTE]
> `role="button"` を意味を持つ `<button>` 要素や `<input type="button">` 要素の代わりに使用する場合は、要素をフォーカス可能にし、{{domxref("Element/click_event", "click")}} イベントと {{domxref("Element/keydown_event", "keydown")}} イベントのイベントハンドラーを定義する必要があります。あらゆる形のユーザー入力を処理するには、<kbd>Enter</kbd> キーと <kbd>Space</kbd> キーの両方を扱います。詳しくは[公式の WAI-ARIA サンプルコード](https://www.w3.org/WAI/ARIA/apg/patterns/button/examples/button/)を参照してください。<sup>(英語)</sup>

通常のボタンウィジェットに加えて、ボタン以外の要素を使用してトグルボタンまたはメニューボタンを作成する場合は、`role="button"` を含める必要があります。

トグルボタンは、オフ（押されていない）またはオン（押されている）のいずれかになる 2 つの状態を持つボタンです。[`aria-pressed`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-pressed) 属性の `true` または `false` の値で、ボタンをトグルボタンとして認識します。

メニューボタンは、メニューを制御するボタンであり、 [`aria-haspopup`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-haspopup) プロパティ属性に `menu` または `true` が設定されています。

### すべての子孫は表示用になる

プラットフォームのアクセシビリティ API で表わす際に、ユーザーインターフェイスのコンポーネントの種類によっては、テキストしか含むことができないことがあります。アクセシビリティ API には、`button` に含まれる意味を持つ要素を表現する方法がありません。この制限に対応するため、ブラウザーは任意の `button` 要素のすべての子孫要素に [`presentation`](/ja/docs/Web/Accessibility/ARIA/Reference/Roles/presentation_role) ロールを自動的に適用します。これは、`presentation` ロールが意味を持つ子要素に対応しないためです。

例えば、見出しを含む以下の `button` 要素を考えてみましょう。

```html
<div role="button"><h3>このボタンの見出し</h3></div>
```

`button` の子孫は表示用途になるので、以下のコードと等価になります。

```html
<div role="button"><h3 role="presentation">このボタンの見出し</h3></div>
```

支援技術のユーザーの視点からは、見出しが存在しないことになります。上記のコード片は以下のものと[アクセシビリティツリー](/ja/docs/Glossary/Accessibility_tree)上では同じになるからです。

```html
<div role="button">このボタンの見出し</div>
```

### 関連する WAI-ARIA のロール、ステート、プロパティ

- [`aria-pressed`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-pressed)
  - : ボタンをトグルボタンとして定義します。 `aria-pressed` の値は、ボタンの状態を表します。 値には、ボタンが現在押されていない場合は `aria-pressed="false"`、ボタンが現在押されていることを示す `aria-pressed="true"`、ボタンが部分的に押されていると見なされる場合は `aria-pressed="mixed"` が含まれます。 属性が省略されているか、デフォルト値の `aria-pressed="undefined"` に設定されている場合、要素は押されている状態をサポートしません。
- [`aria-expanded`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-expanded)
  - : ボタンが他の要素のグループ化を制御している場合、`aria-expanded` 状態は、制御されているグループ化が現在展開されているか折りたたまれているかを示します。 ボタンに `aria-expanded="false"` が設定されている場合、グループ化は現在展開されていません。 ボタンに `aria-expanded="true"` が設定されている場合、現在展開されています。 ボタンに `aria-expanded="undefined"` が設定されているか、属性が省略されている場合、展開不可能です。

### 基本的なボタン

ボタンには常にアクセス可能な名前を付ける必要があります。 ほとんどのボタンでは、この名前はボタン内のテキストと同じになります。 場合によっては、例えばアイコンで表されるボタンの場合、アクセス可能な名前は [`aria-label`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-label) または [`aria-labelledby`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-labelledby) 属性から提供される場合があります。

### トグルボタン

トグルボタンには通常、押された状態と押されていない状態の 2 つの状態があります。3 つ目の混合状態は、他のトグルボタンやチェックボックスなど、すべてが同じ値を共有するわけではない要素を制御するトグルボタンで使用できます。要素がトグルボタンであるかどうかは、ネイティブのボタン要素でない場合、ボタン (`button`) ロールに加えて [`aria-pressed`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-pressed) 属性で示すことができます。

- `aria-pressed` が使用されていない場合、または "undefined" 状態に設定されている場合、ボタンはトグルボタンではありません。
- `aria-pressed="false"` が使用されている場合、ボタンは現在押されていないトグルボタンです。
- `aria-pressed="true"` が使用されている場合、ボタンは現在押されているトグルボタンです。
- `aria-pressed="mixed"` が使用されている場合、ボタンは部分的に押されていると見なされます。

例として、「ミュート」というラベルの付いたオーディオプレーヤーのミュートボタンは、`aria-pressed` 状態を true に設定することで、音がミュートされていることを示します。 トグルボタンのラベルは、その状態が変化しても変更してはいけません。 この例では、ラベルは「ミュート」のままで、スクリーンリーダーは、`aria-pressed` の値に応じて、「ミュートトグルボタンが押されました」や「ミュートトグルボタンが押されていません」と読み上げます。 ボタンのラベルを「ミュート」から「ミュート解除」に変わるようなデザインであれば、トグルボタンは適切ではないため、`aria-pressed` 属性は省略されます。

### キーボード操作

| キー             | 機能                       |
| ---------------- | -------------------------- |
| <kbd>Enter</kbd> | ボタンをアクティブ化する。 |
| <kbd>Space</kbd> | ボタンをアクティブ化する。 |

ボタンのアクティブ化に続いて、ボタンが実行するアクションの種類に応じてフォーカスが設定されます。 例えば、ボタンをクリックしてダイアログを開いた場合、フォーカスはダイアログに移動する必要があります。 ボタンがダイアログを閉じる場合、ダイアログのコンテキストで実行された機能が論理的に別の要素につながる場合を除いて、フォーカスはダイアログを開いたボタンに戻る必要があります。 オーディオファイルのミュートやミュート解除など、ボタンが現在のコンテキストを変更する場合、通常はボタンにフォーカスが残ります。

### 必要な JavaScript 機能

#### 必要なイベントハンドラー

ボタンは、マウス、タッチ、およびキーボードのユーザーが操作できます。 ネイティブな HTML の `<button>` 要素の場合、ボタンの `onclick` イベントは、マウスクリックの場合、およびボタンにフォーカスがあるときにユーザーが <kbd>Space</kbd> または <kbd>Enter</kbd> を押した場合に発生します。 ただし、別のタグを使用してボタンを作成すると、`role="button"` が使用されている場合でも、`onclick` イベントはマウスカーソルでクリックされたときにのみ発生します。 このため、<kbd>Space</kbd> キーまたは <kbd>Enter</kbd> キーが押されたときにボタンがトリガーされるように、個別のキーイベントハンドラーを要素に追加する必要があります。

- `onclick`
  - : マウスクリックイベントやタッチイベントを使用してボタンがアクティブ化されたときに発生するイベントを処理します。
- `onKeyDown`
  - : キーボードの Enter キーまたは Space キーを使用してボタンがアクティブ化されたときに発生するイベントを処理します（[非推奨の onKeyPress](/ja/docs/Web/API/Element/keypress_event) ではないことに注意してください）。

## アクセシビリティの注意事項

ボタンはインタラクティブなコントロールであるため、フォーカス可能です。`button` ロールを、それ自体ではフォーカスできない要素（`<span>`、`<div>`、`<p>` など）に追加する場合、ボタンをフォーカス可能にするために `tabindex` 属性を使用する必要があります。

> [!WARNING]
> リンクにボタンロールを付ける場合は注意してください。ボタンは <kbd>Space</kbd> キーまたは <kbd>Enter</kbd> キーで操作しますが、リンクは <kbd>Enter</kbd> キーで操作します。つまり、リンクをボタンのように動作させる場合、`role="button"` を追加するだけでは不十分です。ネイティブボタンと同じ動作にするには、<kbd>Space</kbd> キーを検出するキーイベントハンドラーも追加する必要があります。

`button` ロールを使用すると、スクリーンリーダーは要素をボタンとして読み上げます。通常、「クリック」の後にボタンのアクセス可能な名前が続きます。アクセス可能な名前は、要素の内容、`aria-label` の値、`aria-labelledby` 属性が参照する要素、または指定されている場合は説明です。

## ベストプラクティス

リンクがボタンのアクションを実行する場合、その要素に `role="button"` を指定すると、支援技術を利用するユーザーが要素の機能を理解するのに役立ちます。ただし、より良い方法は、機能と ARIA ロールに合うように視覚デザインを調整することです。可能な場合は、`button` ロールではなく、ネイティブ HTML のボタン（`<button>`、`<input type="button">`、`<input type="submit">`、`<input type="reset">`、`<input type="image">`）を使用してください。ネイティブ HTML のボタンは、すべてのユーザーエージェントと支援技術に対応しており、追加のカスタマイズなしでキーボード操作とフォーカスに関する要件を満たします。

## 例

### 基本的なボタンの例

この例では、 span 要素にボタン (`button`) ロールが与えられています。 `<span>` 要素が使用されるため、ボタンをフォーカス可能にし、ページのタブ順序の一部にするために、`tabindex` 属性が必要です。 含まれている CSS スタイルは、`<span>` 要素をボタンのように見せ、ボタンにフォーカスがあるときに視覚的な合図を提供するために提供されています。

`handleCommand` イベントハンドラーは、マウスクリックまたは <kbd>Space</kbd> キーや <kbd>Enter</kbd> キーでボタンをアクティブ化したときに処理を実行します。この例では、名前のリストに新しい名前を追加します。

テキストボックスに名前を入れて、例を試してください。 ボタンを押すと、名前がリストに追加されます。

#### HTML

```html
<h1>ARIA ボタンの例</h1>
<ul id="nameList"></ul>
<label for="newName">名前を入力してください: </label>
<input type="text" id="newName" />
<span role="button" tabindex="0">名前を追加</span>
```

#### CSS

```css
[role="button"] {
  padding: 2px;
  background-color: navy;
  color: white;
  cursor: default;
}
[role="button"]:hover,
[role="button"]:focus,
[role="button"]:active {
  background-color: white;
  color: navy;
}
ul {
  list-style: none;
}
```

#### JavaScript

```js
function handleCommand(event) {
  // マウスクリックと Enter / Space による
  // キーボード操作を処理

  // Enter と Space 以外のキーではコマンドを起動しない
  if (
    event instanceof KeyboardEvent &&
    event.key !== "Enter" &&
    event.key !== " "
  ) {
    return;
  }

  // input 要素から新しい名前を取得
  const newNameInput = document.getElementById("newName");
  const name = newNameInput.value;
  newNameInput.value = ""; // テキストフィールドをクリア
  newNameInput.focus(); // 次の名前を入力できるようフォーカス

  // 空の項目は追加しない
  if (name.length > 0) {
    const listItem = document.createElement("li");
    listItem.appendChild(document.createTextNode(name));

    // リストに名前を追加
    const list = document.getElementById("nameList");
    list.appendChild(listItem);
  }
}

const btn = document.querySelector("span[role='button']");
btn.addEventListener("click", handleCommand);
btn.addEventListener("keydown", handleCommand);
```

#### 結果

{{EmbedLiveSample("Basic_button_example")}}

### トグルボタンの例

このスニペットでは、{{HTMLElement("span")}} 要素がボタン (`button`) ロールと `aria-pressed` 属性を使用してトグルボタンに変換されます。 ボタンがアクティブ化すると、`aria-pressed` の値の状態が切り替わり、`true` から `false` になり、そしてまた元に戻ります。

#### HTML

```html
<button type="button">音声をミュート</button>

<span role="button" tabindex="0" aria-pressed="false"> 音声をミュート </span>

<audio
  id="audio"
  src="https://soundbible.com/mp3/Tyrannosaurus%20Rex%20Roar-SoundBible.com-807702404.mp3">
  このブラウザーは `audio` 要素に対応していません。
</audio>
```

#### CSS

```css
button,
[role="button"] {
  padding: 3px;
  border: 2px solid transparent;
}

button:active,
button:focus,
[role="button"][aria-pressed="true"] {
  border: 2px solid black;
}
```

#### JavaScript

```js
function handleBtnClick(event) {
  toggleButton(event.target);
}

function handleBtnKeyDown(event) {
  // Space または Enter が押されたか確認
  // "Spacebar" は IE11 対応
  if (event.key === " " || event.key === "Enter" || event.key === "Spacebar") {
    // Space キーでのスクロールを防止
    event.preventDefault();
    toggleButton(event.target);
  }
}

function toggleButton(element) {
  const audio = document.getElementById("audio");

  // ボタンが押されているか確認
  const pressed = element.getAttribute("aria-pressed") === "true";

  // aria-pressed を反転
  element.setAttribute("aria-pressed", !pressed);

  // オーディオファイルの再生状態を切り替え
  if (pressed) {
    audio.pause();
  } else {
    audio.play();
  }
}

const button = document.querySelector("button");
const spanButton = document.querySelector("span[role='button']");
button.addEventListener("click", handleBtnClick);
button.addEventListener("keydown", handleBtnKeyDown);
spanButton.addEventListener("click", handleBtnClick);
spanButton.addEventListener("keydown", handleBtnKeyDown);
```

#### 結果

{{EmbedLiveSample('Toggle_button_example')}}

## 仕様書

{{Specifications}}

## 関連情報

- {{HTMLElement('button')}} 要素
- {{HTMLElement("input")}} 要素
- [`<input type="button">`](/ja/docs/Web/HTML/Reference/Elements/input/button)
- [`<input type="submit">`](/ja/docs/Web/HTML/Reference/Elements/input/submit)
- [`<input type="reset">`](/ja/docs/Web/HTML/Reference/Elements/input/reset)
- [`aria-pressed`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-pressed)
- [`aria-expanded`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-expanded)
- [`aria-haspopup`](/ja/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-haspopup)
- [Strong native semantics in HTML5](https://html.spec.whatwg.org/multipage/dom.html#aria-usage-note)<sup>(英語)</sup>
- [HTML での ARIA の使用に関する注意事項](https://w3c.github.io/using-aria/)<sup>(英語)</sup>
- [公式の WAI-ARIA サンプルコード](https://www.w3.org/WAI/ARIA/apg/patterns/button/examples/button/)<sup>(英語)</sup>

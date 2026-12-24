---
title: "Element: startViewTransition() メソッド"
short-title: startViewTransition()
slug: Web/API/Element/startViewTransition
l10n:
  sourceCommit: afcdfa050626bb7eb05ee693df8997020db9ff2e
---

{{APIRef("View Transition API")}}{{SeeCompatTable}}

**`startViewTransition()`** は、{{domxref("Element")}} インターフェイスのメソッドで、新しい同一文書 ({{glossary("SPA")}}) の[要素スコープ](/ja/docs/Web/API/View_Transition_API/Using_element-scoped)の[ビュー遷移](/ja/docs/Web/API/View_Transition_API)を開始し、それを表す {{domxref("ViewTransition")}} オブジェクトを返します。

`startViewTransition()` が呼び出されたときに実行される一連の手順は、「[ビュー遷移のプロセス](/ja/docs/Web/API/View_Transition_API/Using#ビュー遷移のプロセス)」の節で説明されています。

## 構文

```js-nolint
startViewTransition()
startViewTransition(updateCallback)
startViewTransition(options)
```

### 引数

- `updateCallback` {{optional_inline}}
  - : SPA ビュー遷移の処理中に要素の DOM ツリーを更新するために呼び出されるコールバック関数です。この関数は {{jsxref("Promise")}} を返します。コールバックは、API が現在のページのスナップショットを取得した後に呼び出されます。コールバックが返すプロミスが履行されると、次のフレームでビュー遷移が開始します。コールバックが返すプロミスが拒否されると、遷移は中止されます。
- `options` {{optional_inline}}
  - : ビュー遷移を構成するオプションを含むオブジェクトです。次のプロパティを含めることがあります。
    - `update` {{optional_inline}}
      - : 上記の `updateCallback` と同じ関数です。既定値は `null` です。
    - `types` {{optional_inline}}
      - : ビュー遷移に適用される型を表す文字列の配列です。[ビュー遷移の型](/ja/docs/Web/API/View_Transition_API/Using_types)を使用すると、発生する遷移の型に基づいて CSS スタイルや JavaScript ロジックを選択的に適用できます。既定値は空配列です。

### 返値

{{domxref("ViewTransition")}} オブジェクトのインスタンスです。

## 解説

要素に対して `Element.startViewTransition()` を呼び出すと、その要素の DOM サブツリーをスコープとするビュー遷移が作成されます。`startViewTransition()` コールバック内で実行される DOM の変更は、呼び出し元の要素の DOM サブツリー内で行われた場合にのみ遷移します。この要素はビュー遷移の「ルート」と呼ばれ、DOM サブツリーはビュー遷移の「スコープ」と呼ばれます。

要素スコープのビュー遷移の[擬似要素ツリー](/ja/docs/Web/API/View_Transition_API/Using#さまざまな要素に対する様々なアニメーション)は、次の例に示すように、遷移ルート要素の内側に配置されます。この例では、リンク上でビュー遷移が実行されています。

```plain
<a href="#">
  ├─ ::view-transition
  │  └─ ::view-transition-group(root)
  │     └─ ::view-transition-image-pair(root)
  │        ├─ ::view-transition-old(root)
  │        └─ ::view-transition-new(root)
  |
  |
  "リンクテキスト"
</a>
```

要素スコープのビュー遷移には、文書スコープのビュー遷移に比べて多くの利点があります。

- 同時に複数実行できます。
- 実行中は、ビュー遷移のスコープ内のみ、遷移が終了するまで操作できなくなります。ページの残りの部分は操作できます。文書スコープのビュー遷移では、遷移が完了するまでページ全体が操作できなくなります。
- 遷移の擬似要素ツリーはページ全体ではなく要素スコープの上に配置されるため、文書スコープの遷移アニメーション開始時に重なり合った要素が更新対象の下に消えるなどの問題が発生しません。
- スコープの内容が {{cssxref("overflow")}} を使用して切り抜かれている場合、ビュー遷移中も切り抜かれたままになります。文書スコープのビュー遷移では、擬似要素ツリーがページ全体にわたって描画されるため、切り抜きコンテナーからはみ出します。

## 例

詳しくは、[要素スコープのビュー遷移の使用](/ja/docs/Web/API/View_Transition_API/Using_element-scoped)を参照してください。

### スライドショーをアニメーション表示

これは、ボタンをクリックしたときに要素スコープのビュー遷移を使用してスライドショーへの DOM の変更を滑らかにアニメーション表示する基本的な例です。

#### HTML

HTML には、スライドショーを表す {{htmlelement("section")}} 要素、スライドのコンテンツを変更するために押す {{htmlelement("button")}} 要素、および周囲の {{htmlelement("p")}} コンテンツが含まれます。

```html live-sample___basic_usage
<p>
  これはスライドショーの前の段落です。ビュー遷移中もこの内容は変わりません。
</p>
<section>スライド 1</section>
<button>スライドを更新</button>
<p>
  これはスライドショーの後の段落です。スライドを更新しても内容は変わりません。
</p>
```

#### CSS

CSS は [flexbox](/ja/docs/Learn_web_development/Core/CSS_layout/Flexbox) を使用してスライドのコンテンツを中央揃えし、{{CSSXRef("::view-transition-group")}} 擬似要素を介してビュー遷移の {{cssxref("animation-duration")}} を `1s` に設定します。

```css hidden live-sample___basic_usage
html {
  font-family: sans-serif;
}
section {
  height: 200px;
  font-size: 2rem;
  background-color: green;
}
button {
  position: absolute;
  top: 5px;
  right: 5px;
}
```

```css live-sample___basic_usage
section {
  display: flex;
  justify-content: center;
  align-items: center;
}
::view-transition-group(root) {
  animation-duration: 1s;
}
```

#### JavaScript

スクリプトは、`<section>` 要素と `<button>` 要素への参照を取得し、ボタンに `click` イベントリスナーを追加するところから始めます。

```js live-sample___basic_usage
const slide = document.querySelector("section");
const btn = document.querySelector("button");
btn.addEventListener("click", handleClick);
```

次に、スライドのコンテンツと背景色を 2 組の値で切り替える `updateSlide()` 関数を定義します。

```js live-sample___basic_usage
function updateSlide() {
  if (slide.textContent === "スライド 1") {
    slide.textContent = "スライド 2";
    slide.style.backgroundColor = "orange";
  } else {
    slide.textContent = "スライド 1";
    slide.style.backgroundColor = "green";
  }
}
```

最後に、イベントハンドラー関数 `handleClick()` を定義します。ボタンがクリックされたとき、まず `Element.startViewTransition()` が存在するかを確認し、存在しない場合は `updateSlide()` 関数を実行して `return` します。これにより、対応していないブラウザーでもアニメーションなしで更新が動作します。`Element.startViewTransition()` に対応している場合は `<section>` 要素に対して呼び出し、コールバック内で `updateSlide()` を呼び出します。

```js live-sample___basic_usage
function handleClick() {
  if (!slide.startViewTransition) {
    updateSlide();
    return;
  }

  const transition = slide.startViewTransition(() => {
    updateSlide();
  });
}
```

#### 結果

{{EmbedLiveSample("basic_usage", "100%", "340")}}

「スライドを更新」ボタンをクリックすると、スライド要素の DOM が更新され、ビュー遷移を確認できます。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("Element.activeViewTransition")}}
- {{domxref("Document.startViewTransition()")}}
- {{CSSXRef(":active-view-transition")}} 擬似クラス
- {{cssxref(":active-view-transition-type", ":active-view-transition-type()")}} 擬似クラス
- [ビュー遷移 API](/ja/docs/Web/API/View_Transition_API)
- [ビュー遷移 API の使用](/ja/docs/Web/API/View_Transition_API/Using)
- [ビュー遷移の型の使用](/ja/docs/Web/API/View_Transition_API/Using_types)
- [要素スコープのビュー遷移の使用](/ja/docs/Web/API/View_Transition_API/Using_element-scoped)

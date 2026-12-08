---
title: "`random-item()` 関数"
short-title: random-item()
slug: Web/CSS/Reference/Values/random-item
l10n:
  sourceCommit: 8ccbb2a6a7f6df549f6e594c420051b3caa145e9
---

**`random-item()`** は [CSS](/ja/docs/Web/CSS) の[関数](/ja/docs/Web/CSS/Reference/Values/Functions)で、値のリストから 1 つをランダムに選び、プロパティ値として使用します。

{{InteractiveExample("CSS デモ: random-item()")}}

```html interactive-example
<div class="box"></div>
<div class="box"></div>
<div class="box"></div>
<div class="box"></div>
```

```css interactive-example
body {
  display: flex;
  gap: 1rem;
}

.box {
  width: 60px;
  height: 60px;
  background-color: random-item(
    auto,
    tomato,
    gold,
    mediumseagreen,
    royalblue,
    orchid
  );
}

@supports not (color: random-item(auto, red, blue)) {
  body::before {
    content: "このブラウザーは random-item() 関数に対応していません。";
  }
}
```

## 構文

```css
/* 基本的な使い方 */
random-item(auto, red, green, blue)
random-item(auto, 1px, 5px, 10px)
random-item(auto, 1px solid black, 3px dashed red)

/* カスタムの <random-key> を指定 */
random-item(--my-key, red, green, blue)
random-item(fixed 0.5, red, green, blue)

/* スコープを指定 */
random-item(element-scoped, red, green, blue)
random-item(property-scoped, red, green, blue)
random-item(property-index-scoped, red, green, blue)
random-item(--my-key element-scoped, red, green, blue)
```

### 引数

`random-item(<random-key>, <items>)` 関数は、次の引数を受け取ります。

- {{cssxref("random-key")}}
  - : 文書内のどの関数が乱数基準値を共有するかを制御します。`auto`、{{cssxref("dashed-ident")}}、スコープキーワード `element-scoped`、`property-scoped`、`property-index-scoped` のいずれか（必要に応じて `<dashed-ident>` と組み合わせる）、または `fixed <number>` を指定します。
- `<items>`
  - : 選択対象となる 1 つ以上の値をカンマ区切りで並べたリストです。各項目は、この関数を使用する箇所で有効な値である必要があります。

### 返値

項目のリストからランダムに選択された 1 つの項目です。

## 解説

`random-item()` 関数を使うと、JavaScript を使わずにページに変化を加えられます。有効な値のリストを指定すると、ブラウザーがその中から 1 つをランダムに選択します。例えば、色のリストを指定すると、カードのグループ内で各カードに異なるアクセントカラーを適用できます。同様に、アニメーション名のリストを指定すると、各カードにランダムに選ばれたアニメーションを適用できます。

第一引数は `<random-key>` で、文書内のどの乱数関数が同じ乱数基準値を共有するかを定義します。`<random-key>` は必須で、第一引数に指定する必要があります。これは、`<random-key>` が省略可能な {{cssxref("random()")}} 関数とは異なります（指定する場合は第一引数です）。リストの項目には {{cssxref("dashed-ident")}} のように `<random-key>` に見える値も指定できるためです。`<random-key>` が必須でなければ、ブラウザーは第一引数が `<random-key>` なのか項目なのかを判別できません。

第二引数は、選択対象の項目（値）をカンマ区切りで並べたリストです。各項目は、関数を使用する場面において正しいデータ型の有効な値である必要があります。場面によっては、{{cssxref("var()")}} 関数、スペース区切りの値リスト、または空の値も有効です。この関数は、カンマ区切りのリストから項目を 1 つランダムに返します。どの項目も選ばれる確率は同じです。

### 置換

`random-item()` 関数は {{cssxref("var()")}} と同様に機能します。プロパティ値が検査される前に、関数が選択された項目に置き換えられます。これにより、次のようになります。

- `random-item()` を使う宣言は、関数自体の構文が正しければ有効です。ブラウザーは、各項目がそのプロパティに対して有効な値かどうかや、第一引数が有効な `<random-key>` かどうかを検査しません。
- 項目は、要素の[計算値](/ja/docs/Web/CSS/Guides/Cascade/Property_value_processing#計算値)が決まるときに選択されます。継承されるのは `random-item()` 関数ではなく選択された項目です。そのため、プロパティを継承する子要素は親と同じ値を取得します。
- 選択された項目がプロパティに対して有効な値でない場合、または第一引数が有効な `<random-key>` でない場合、その宣言は[計算値の時点で無効](/ja/docs/Web/CSS/Guides/Syntax/Error_handling#無効なカスタムプロパティ)になります。通常の無効な宣言とは異なり、ほかの宣言を優先するためにこの宣言が無視されることはありません。継承されるプロパティの場合は[継承値](/ja/docs/Web/CSS/Guides/Cascade/Inheritance)が、それ以外の場合は[初期値](/ja/docs/Web/CSS/Guides/Cascade/Property_value_processing#初期値)が設定されます。

### 乱数の選択結果の共有

{{cssxref("random-key")}} は、どの乱数関数が乱数基準値を共有するかを決めます。2 つの `random-item()` 関数が同じ乱数基準値を共有し、項目数も同じ場合、常にリスト内の同じ位置にある項目を選択します。これにより、[プロパティ間で乱数の選択結果を一致させる例](#プロパティ間で乱数の選択結果を一致させる)のように、複数の選択結果を対応させられます。

同じ `<random-key>` を指定した `random-item()` 関数と `random()` 関数も、乱数基準値を共有します。

## 形式文法

{{csssyntax}}

## 例

### 要素ごとにランダムな色を選択する

この例では、各カードの背景色を色のリストからランダムに選択します。

#### HTML

```html
<ul>
  <li>りんご</li>
  <li>バナナ</li>
  <li>さくらんぼ</li>
  <li>デーツ</li>
  <li>エルダーベリー</li>
  <li>イチジク</li>
</ul>
```

#### CSS

`auto` キーワードにより、それぞれの `<li>` 要素が独自の色を選択します。

```css
ul {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
  padding: 0;
  list-style: none;
}

li {
  padding: 1rem;
  font-size: 1.25rem;
  background-color: random-item(auto, lightpink, khaki, lightgreen, lightblue);
}
```

```css hidden
@layer no-support {
  @supports not (color: random-item(auto, red, blue)) {
    body::before {
      content: "このブラウザーは random-item() 関数に対応していません";
      background-color: wheat;
      display: block;
      text-align: center;
      padding: 1rem 0;
      margin-bottom: 1rem;
    }
  }
}
```

#### 結果

{{EmbedLiveSample("Choosing a random color for each element", "", 200)}}

各カードには、4 色のうち 1 色が背景色として適用されます。ページを再読み込みすると、別の組み合わせが表示されます。

### プロパティ間で乱数の選択結果を一致させる

この例では、複数の `random-item()` 関数で `<random-key>` を使い、一連のカードに背景色と枠線の色が対応したテーマをランダムに適用します。

#### HTML

```html
<ul>
  <li>りんご</li>
  <li>バナナ</li>
  <li>さくらんぼ</li>
  <li>デーツ</li>
  <li>エルダーベリー</li>
  <li>イチジク</li>
</ul>
```

#### CSS

2 つの `random-item()` 関数は、同じ `<random-key>` の `--theme element-scoped` を使います。`--theme` によって 2 つのプロパティが乱数基準値を共有し、`element-scoped` によって要素ごとに異なる乱数基準値が使われます。どちらの `random-item()` 関数も項目数が同じなので、背景色と枠線の色は常にリスト内の同じ位置から選択されます。

```css
ul {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
  padding: 0;
  list-style: none;
}

li {
  padding: 1rem;
  font-size: 1.25rem;
  border: 4px solid;
  background-color: random-item(
    --theme element-scoped,
    lightpink,
    khaki,
    lightblue
  );
  border-color: random-item(
    --theme element-scoped,
    deeppink,
    goldenrod,
    royalblue
  );
}
```

```css hidden
@layer no-support {
  @supports not (color: random-item(auto, red, blue)) {
    body::before {
      content: "このブラウザーは random-item() 関数に対応していません";
      background-color: wheat;
      display: block;
      text-align: center;
      padding: 1rem 0;
      margin-bottom: 1rem;
    }
  }
}
```

#### 結果

{{EmbedLiveSample("Matching random choices across properties", "", 200)}}

各カードにはランダムなテーマが適用されますが、枠線の色は常に背景色と対応します。ピンク色のカードには濃いピンク色、黄色のカードには金色、青色のカードにはロイヤルブルーの枠線が付きます。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{cssxref("random()")}}
- {{cssxref("random-key")}}
- {{cssxref("var()")}}
- [CSS の値と単位](/ja/docs/Web/CSS/Guides/Values_and_units)モジュール

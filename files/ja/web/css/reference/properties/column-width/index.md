---
title: "`column-width` プロパティ (CSS)"
short-title: column-width
slug: Web/CSS/Reference/Properties/column-width
l10n:
  sourceCommit: d1cf7346516383565b51a125c064ae3d5d893526
---

**`column-width`** は [CSS](/ja/docs/Web/CSS) のプロパティで、段組みレイアウトにおける理想的な段の幅を設定します。

{{InteractiveExample("CSS デモ: column-width")}}

```css interactive-example-choice
column-width: auto;
```

```css interactive-example-choice
column-width: 6rem;
```

```css interactive-example-choice
column-width: 120px;
```

```css interactive-example-choice
column-width: 18ch;
```

```html-nolint interactive-example
<section id="default-example">
  <p id="example-element">
    ロンドン。ミカエル学期の終わり、リンカーンズ・イン・ホールに大法官が座っています。容赦のない 11 月の天候。街は、まるで地球から水が引き始めたばかりのように泥だらけで、ホルボーン・ヒルを象のようなトカゲのようによちよち歩く、体長 12 メートルほどのメガロサウルスに出会っても不思議ではないでしょう。
  </p>
</section>
```

```css interactive-example
#example-element {
  width: 100%;
  columns: auto;
  text-align: left;
}
```

## 構文

```css
/* キーワード値 */
column-width: auto;

/* <length> 値 */
column-width: 60px;
column-width: 15.5em;
column-width: 3.3vw;

/* グローバル値 */
column-width: inherit;
column-width: initial;
column-width: revert;
column-width: revert-layer;
column-width: unset;
```

### 値

このプロパティは、以下のいずれかの値で指定します。

- {{cssxref("&lt;length&gt;")}}
  - : 段の最適な幅のヒントを与えます。実際の段の幅は指定された値と異なります。空間を埋める必要がある場合は広くなる可能性があり、利用可能な幅が狭すぎる場合は狭くなる可能性があります。この値は正の数だけで、そうでなければ宣言は無効になります。パーセント値も無効です。
- `auto`
  - : 段の幅は {{cssxref("column-count")}} などの他の CSS プロパティによって決定されます。

## 解説

`column-width` プロパティは、段組みレイアウトにおける推奨される段の幅を指定します。コンテナーには、指定された `column-width` より狭い段を含めずに収まるだけの段数が配置されます。コンテナーの幅が指定された値より狭い場合、単一の段の幅は宣言された段の幅より狭くなります。

このプロパティは、様々な画面サイズに合うレスポンシブデザインの作成に役立ちます。特に優先度を持つ {{cssxref("column-count")}} プロパティがある場合、正確な段の幅を得るには、関連するすべての長さの値を指定する必要があります。横書きの場合、それらは {{cssxref("width")}}、`column-width`、{{cssxref("column-gap")}}、{{cssxref("column-rule-width")}}です。

`column-width` プロパティは、{{cssxref("column-height")}} プロパティおよび {{cssxref("column-count")}} プロパティとともに、一括指定の {{cssxref("columns")}} を使用して設定できます。

## 公式定義

{{cssinfo}}

## 形式文法

{{csssyntax}}

## 例

### 段の幅をピクセル数で設定

#### HTML

```html live-sample___setting_column_width_in_pixels
<p class="content-box">
  Lorem ipsum dolor sit amet, consectetuer adipiscing elit, sed diam nonummy
  nibh euismod tincidunt ut laoreet dolore magna aliquam erat volutpat. Ut wisi
  enim ad minim veniam, quis nostrud exercitation ullamcorper suscipit lobortis
  nisl ut aliquip ex ea commodo consequat.
</p>
```

#### CSS

```css live-sample___setting_column_width_in_pixels
.content-box {
  column-width: 100px;
}
```

#### 結果

{{EmbedLiveSample('Setting_column_width_in_pixels', 'auto', 160)}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{cssxref("column-count")}}
- {{cssxref("column-height")}}
- {{cssxref("columns")}} 一括指定
- [学習: 段組みレイアウト](/ja/docs/Learn_web_development/Core/CSS_layout/Multiple-column_Layout) （レイアウトの学習）
- [段組みの基本概念](/ja/docs/Web/CSS/Guides/Multicol_layout/Basic_concepts)

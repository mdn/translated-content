---
title: "`<ratio>` データ型"
short-title: <ratio>
slug: Web/CSS/Reference/Values/ratio
l10n:
  sourceCommit: c88e03530319b73272fd4f9a9f6ebe878f026004
---

**`<ratio>`** は [CSS](/ja/docs/Web/CSS) の[データ型](/ja/docs/Web/CSS/Reference/Values/Data_types)で、2 つの値の比例関係を表します。主にアスペクト比を表します。これは幅と高さの関係を表します。例えば、`<ratio>` はメディアクエリー {{cssxref("@media")}} における `aspect-ratio` メディア特性の値として、コンテナークエリー {{cssxref("@container")}} における `aspect-ratio` サイズ特性の値として、CSS {{cssxref("aspect-ratio")}} プロパティの値として使用します。

## 構文

`<ratio>` データ型は {{cssxref("&lt;number&gt;")}} に続くフォワードスラッシュ ('/', Unicode `U+002F SOLIDUS`) と 2 つ目の {{cssxref("&lt;number&gt;")}} から成ります。数字はどちらも正の値でなければなりません。スラッシュの前後の空白は省略可能です。最初の数字は幅を表し、 2 つ目は高さを表します。また、値として単一の {{cssxref("&lt;number&gt;")}} を指定することもできます。

2 つの比率は、割り算した結果の数値を用いて比較します。例えば、16/16 は 16/9 よりも小さいです。前者は 1 に、後者は 1.7 にそれぞれ換算されるからです。これは、縦長の画面のアスペクト比は横長の画面よりも小さく、縦向き画像のアスペクト比は横向き画像よりも小さいということです。

### 一般的なアスペクト比

| 比率                      |                                             | 用例                                                               |
| ------------------------- | ------------------------------------------- | ------------------------------------------------------------------ |
| `4/3` または `1.33333`    | ![高さ 3 対幅 4 の矩形](ratio4_3.png)       | 20 世紀における伝統的な TV 画面の形状です。                        |
| `16/9` または `1.7777778` | ![高さ 16 対幅 9 の矩形](ratio16_9.png)     | 現代の「ワイド画面」の TV の形状です。                             |
| `185/100` または `1.85`   | ![高さ 1 対幅 1.85 の矩形](ratio1_1.85.png) | 1960 年代から用いられている最も一般的な映画スクリーンの形状です。  |
| `239/100` または `2.39`   | ![高さ 1 対幅 2.39 の矩形](ratio1_2.39.png) | 「ワイドスクリーン」、アナモルフィックな映画スクリーンの形状です。 |

## 形式文法

{{csssyntax}}

## 例

### メディアクエリーでの使用

```css
@media screen and (aspect-ratio >= 16/9) {
  /* … */
}
```

### @container サイズクエリーでの使用

```css
@container (aspect-ratio > 1) and (width < 20em) {
  /* … */
}
```

### CSS プロパティ値としての使用

```css
.square {
  aspect-ratio: 1 / 1;
}
.circle {
  aspect-ratio: 1;
  border-radius: 50%;
}
.portrait {
  aspect-ratio: 5 / 7;
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`aspect-ratio`](/ja/docs/Web/CSS/Reference/At-rules/@media/aspect-ratio) メディア記述子
- [アスペクト比の理解](/ja/docs/Web/CSS/Guides/Box_sizing/Aspect_ratios)
- [CSS コンテナークエリー](/ja/docs/Web/CSS/Guides/Containment/Container_queries)ガイド
- [コンテナーのサイズおよびスタイルクエリーの使用](/ja/docs/Web/CSS/Guides/Containment/Container_size_and_style_queries)ガイド
- [CSS メディアクエリー](/ja/docs/Web/CSS/Guides/Media_queries)モジュール
- [CSS コンテナー](/ja/docs/Web/CSS/Guides/Containment)モジュール
- [CSS ボックスサイズ指定](/ja/docs/Web/CSS/Guides/Box_sizing)モジュール
- [CSS 値と単位](/ja/docs/Web/CSS/Guides/Values_and_units)モジュール

---
title: "`text-autospace-size` プロパティ"
short-title: text-autospace-size
slug: Web/CSS/Reference/Properties/text-autospace-size
l10n:
  sourceCommit: 36c66c79b219d5bbca136c1a82a88ce444f15ddf
---

{{SeeCompatTable}}

**`text-autospace-size`** は [CSS](/ja/docs/Web/CSS) のプロパティで、{{cssxref("text-autospace")}} プロパティが中国語・日本語・韓国語 (CJK) の文字と CJK 以外の文字や数字の間に追加する空間のサイズを設定します。

## 構文

```css
/* <number> 値 */
text-autospace-size: 0.125;
text-autospace-size: 0.25;
text-autospace-size: 0;

/* グローバル値 */
text-autospace-size: inherit;
text-autospace-size: initial;
text-autospace-size: revert;
text-autospace-size: revert-layer;
text-autospace-size: unset;
```

## 値

このプロパティは、単一の値で指定します。

- {{cssxref("&lt;number&gt;")}}
  - : CJK 表意文字の幅に対する比率として、空間のサイズを [`ic`](/ja/docs/Web/CSS/Guides/Values_and_units/Numeric_data_types#ローカルフォント相対的な長さ) 単位で指定します。初期値は `0.125` です。負の値は無効です。

## 解説

`text-autospace-size` プロパティは、{{cssxref("text-autospace")}} プロパティが中国語・日本語・韓国語 (CJK) の文字と CJK 以外の文字や数字の間に追加する空間のサイズを定義します。ブラウザーが表意文字と表意文字以外の文字や数字の間に空間を追加する場合にのみ効果があります。これは、`text-autospace` が `no-autospace` に設定されていない限り発生します。この値は、約物の周囲に追加される空間には影響しません。

この値は負でない `<number>` で、表意文字のサイズを基準にして追加する空間のサイズを指定します。例えば、初期値は `0.125` で、表意文字と表意文字以外の文字や数字の間に表意文字の 8 分の 1に相当する `0.125ic` の空間を追加します。負の値は無効で、`0` は空間を追加しません。

## 公式定義

{{CSSInfo}}

## 形式文法

{{csssyntax}}

## 例

### 空間を広げる

この例では、既定の空間のサイズとそれより大きいサイズを比較します。両方の段落で {{cssxref("text-autospace")}} を `normal` に設定して中国語とラテン文字の間に空間を追加し、2 番目の段落では `text-autospace-size` を使用して空間を 2 倍にします。

#### HTML

表意文字と表意文字以外の文字を含む同じテキストを持つ段落を 2 つ記述します。

```html
<p lang="zh">HTML超文本标记语言</p>
<p lang="zh" class="wide">HTML超文本标记语言</p>
```

#### CSS

すべての段落に基本スタイルを設定します。`wide` クラスの段落では、既定値 `0.125` の 2 倍である `0.25` に `text-autospace-size` を設定します。

```css
p {
  margin: 0;
  text-autospace: normal;
  font: 2rem sans-serif;
}
.wide {
  text-autospace-size: 0.25;
}
```

```css hidden
@supports not (text-autospace-size: 0.25) {
  body::before {
    content: "このブラウザーは text-autospace-size プロパティに対応していません。";
    font-family: sans-serif;
    background-color: wheat;
    padding: 1rem 0;
    text-align: center;
  }
}
```

#### 結果

{{EmbedLiveSample("increasing_the_spacing", "100%", 120)}}

2 番目の段落では、"HTML" と中国語の文字の間の空間が 2 倍の幅になります。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{cssxref("text-autospace")}}
- {{cssxref("text-spacing-trim")}}
- [`ic`](/ja/docs/Web/CSS/Guides/Values_and_units/Numeric_data_types#ローカルフォント相対的な長さ) 単位
- [CSS テキスト](/ja/docs/Web/CSS/Guides/Text)モジュール

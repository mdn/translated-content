---
title: "`<hex-color>` データ型"
short-title: <hex-color>
slug: Web/CSS/Reference/Values/hex-color
l10n:
  sourceCommit: c88e03530319b73272fd4f9a9f6ebe878f026004
---

**`<hex-color>`** は [CSS](/ja/docs/Web/CSS) の[データ型](/ja/docs/Web/CSS/Reference/Values/Data_types)で、[sRGB](/ja/docs/Glossary/RGB) 色の原色成分（赤、緑、青）を 16 進数で記述し、その透明度も記述する記法です。

`<hex-color>` 値は、{{cssxref("&lt;color&gt;")}} が使用できるところならどこでも使用することができます。

## 構文

```plain
#RGB        // 3 値構文
#RGBA       // 4 値構文
#RRGGBB     // 6 値構文
#RRGGBBAA   // 8 値構文
```

### 値

- `R` または `RR`
  - : 色の赤成分を表す 16 進数で、`0` から `ff` (255) までの値を取り、大文字と小文字を区別しません。値が 1 桁の場合は、`1` が `11` になるように複製されます。
- `G` または `GG`
  - : 色の緑成分を表す 16 進数で、`0` から `ff` (255) までの値を取り、大文字と小文字を区別しません。値が 1 桁の場合は、`c` が `cc` になるように複製されます。
- `B` または `BB`
  - : 色の青成分を表す 16 進数で、`0` から `ff` (255) までの値を取り、大文字と小文字を区別しません。値が 1 桁の場合は、`9` が `99` になるように複製されます。
- `A` または `AA` {{optional_inline}}
  - : 色のアルファ成分（透明度）を表す 16 進数で、`0` から `ff` (255) までの値を取り、大文字と小文字を区別しません。値が 1 桁の場合は、`e` が `ee` になるように複製されます。`0` または `00` は完全に透明な色を、`f` または `ff` は完全に不透明な色を表します。

> [!NOTE]
> 構文では大文字と小文字を区別せず、`#00ff00` は `#00FF00` と同じです。

## 例

### ホットピンクの 16 進数表記

この例には 4 つのホットピンクの四角形が含まれています。それぞれ、桁数の異なる大文字と小文字を区別しない 16 進数表記を使用した、完全に不透明または半透明の背景色です。

#### HTML

```html
<div>
  #F09
  <div class="c1"></div>
</div>
<div>
  #f09a
  <div class="c2"></div>
</div>
<div>
  #ff0099
  <div class="c3"></div>
</div>
<div>
  #FF0099AA
  <div class="c4"></div>
</div>
```

#### CSS

ホットピンクの背景色を、3 値、4 値、6 値、8 値の 16 進表記で作成しています。大文字と小文字の両方を使用しています。

```css hidden
body {
  display: flex;
  justify-content: space-evenly;
  font-family: monospace;
}
div {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}
```

```css
[class] {
  width: 40px;
  height: 40px;
}
.c1 {
  background: #f09;
}
.c2 {
  background: #f09a;
}
.c3 {
  background: #ff0099;
}
.c4 {
  background: #ff0099aa;
}
```

#### 結果

{{EmbedLiveSample("ホットピンクの_16_進数表記", "100%", 100)}}

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{cssxref("&lt;color&gt;")}} データ型
- {{cssxref("named-color")}} データ型
- [`rgb()`](/ja/docs/Web/CSS/Reference/Values/color_value/rgb) 色関数
- [CSS 色](/ja/docs/Web/CSS/Guides/Colors)モジュール

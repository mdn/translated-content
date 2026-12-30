---
title: "`<time-percentage>` データ型"
short-title: <time-percentage>
slug: Web/CSS/Reference/Values/time-percentage
l10n:
  sourceCommit: c88e03530319b73272fd4f9a9f6ebe878f026004
---

**`<time-percentage>`** は [CSS](/ja/docs/Web/CSS) の[データ型](/ja/docs/Web/CSS/Reference/Values/Data_types)で、{{Cssxref("time")}} または {{Cssxref("percentage")}} のいずれかの値を表します。

## 構文

この型に利用できる個々の構文の詳細は、 {{Cssxref("time")}} および {{Cssxref("percentage")}} の文書を参照してください。

## 形式文法

{{csssyntax}}

## 例

### calc() での使用

許可されている型として `<time-percentage>` が指定されているところでは、これはパーセント値が時間として解決されるので、 {{cssxref("calc()")}} の式で利用することができます。

### 有効なパーセント値

```plain example-good
50%
+50%        + 記号は任意
-50%        負号はパーセント値を受け入れるすべてのプロパティで有効とは限らない
```

### 無効なパーセント値

```plain example-bad
50 %        数値とパーセント記号の間に空白は許可されない
```

### 有効な時間

```plain example-good
12s         正の整数
-456ms      負の整数
4.3ms       非整数
14mS        単位には大文字・小文字の区別がないが、大文字は推奨されない。
+0s         先頭に + がついたゼロと単位
-0ms        先頭に - がついたゼロと単位
```

### 無効な時間

```plain example-bad
0           単位のない <length> は有効だが、 <time> では無効。
12.0        これは単位がないので <number> であって <time> ではない。
7 ms        数値と単位の間に空白は許可されない。
```

## 仕様書

{{Specifications}}

## 関連情報

- {{cssxref("&lt;percentage&gt;")}}
- {{cssxref("&lt;time&gt;")}}
- [CSS 値と単位](/ja/docs/Web/CSS/Guides/Values_and_units)モジュール

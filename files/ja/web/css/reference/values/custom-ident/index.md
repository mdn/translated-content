---
title: "`<custom-ident>` データ型"
short-title: <custom-ident>
slug: Web/CSS/Reference/Values/custom-ident
l10n:
  sourceCommit: c88e03530319b73272fd4f9a9f6ebe878f026004
---

**`<custom-ident>`** は [CSS](/ja/docs/Web/CSS) の[データ型](/ja/docs/Web/CSS/Reference/Values/Data_types)で、{{glossary("identifier", "識別子")}}として使用される、ユーザーが定義した任意の文字列を表します。大文字と小文字を区別し、曖昧さを避けるため、文脈によって使用できない値があります。

## 構文

`<custom-ident>` の構文は CSS の識別子 (プロパティ名など) に似ていますが、[大文字と小文字を区別](https://ja.wikipedia.org/wiki/%E3%82%B1%E3%83%BC%E3%82%B9%E3%83%BB%E3%82%BB%E3%83%B3%E3%82%B7%E3%83%86%E3%82%A3%E3%83%96)する点が異なります。次の文字のうち 1 文字以上で構成されます。

- 任意の英字 (`A`-`Z`, `a`-`z`)
- 任意の数字 (`0`-`9`)
- ハイフン (`-`)
- アンダースコア (`_`)
- [エスケープ文字](#エスケープ文字) (バックスラッシュ `\` に続く)
- [Unicode](http://ja.wikipedia.org/wiki/Unicode) 文字 (バックスラッシュ `\` の後に 1～6 桁の 16 進数を続け、Unicode コードポイントを表す)

なお、`id1`、`Id1`、`iD1`、`ID1` は[大文字と小文字を区別](https://ja.wikipedia.org/wiki/%E3%82%B1%E3%83%BC%E3%82%B9%E3%83%BB%E3%82%BB%E3%83%B3%E3%82%B7%E3%83%86%E3%82%A3%E3%83%96)するため、すべて異なる識別子として扱われます。

### エスケープ文字

あらゆる Unicode コードポイントを、エスケープすることで `<custom-ident>` や引用符で囲まれた {{cssxref("string")}} の一部として含めることができます。

CSS では、文字をエスケープする方法がいくつかあります。エスケープシーケンスはバックスラッシュ (`\`) で始まり、以下のものが続きます。

- 1～6 桁の 16 進数 (`ABCDEF0123456789`)。16 進数の後には、任意で空白を続けることができます。16 進エスケープシーケンスは、その数字で指定された値の Unicode コードポイントに置き換わります。後続の 16 進数との間に空白を置くことで、その文字をエスケープシーケンスの一部ではなく、実際の文字として扱えます。
- 16 進数字でも改行文字でもない Unicode コードポイント。

例:

- "&B" は `\26 B` または `\000026B` と書くことができます。
- "hi.there" は `hi\.there` または `hi\002Ethere` と書くことができます。
- "toto?" は `toto\?`, `toto\3F`, `toto\00003F` のように書くことができます。

エスケープシーケンスの後に実際の空白文字を続けるには、空白文字を 2 つ続けて記述してください。

### 禁止されている値

`<custom-ident>` を単一引用符または二重引用符で囲んではいけません。そうすると、{{CSSxRef("&lt;string&gt;")}} として扱われます。また、先頭の文字を数字にしたり、ハイフン (`-`) の直後に数字を置いたりしてはいけません。

曖昧さを避けるため、 `<custom-ident>` を使用する各プロパティでは、特定の値の使用が禁止されています。

- {{CSSxRef("animation-name")}}
  - : グローバル CSS 値 (`unset`, `initial`, `inherit`) を禁止し、 `none` も禁止しています。
- {{CSSxRef("counter-reset")}}, {{CSSxRef("counter-increment")}}
  - : グローバル CSS 値 (`unset`, `initial`, `inherit`) を禁止し、 `none` も禁止しています。
- {{CSSxRef("@counter-style")}}, {{CSSxRef("list-style-type")}}
  - : グローバル CSS 値 (`unset`, `initial`, `inherit`) と、次の値を禁止しています。
    - `none`
    - `inline`
    - `outside`

    また、さまざまなブラウザーには、次のような多くの定義済みの値が実装されています。
    - `disc`
    - `circle`
    - `square`
    - `decimal`
    - `cjk-decimal`
    - `decimal-leading-zero`
    - `lower-roman`
    - `upper-roman`
    - `lower-greek`
    - `lower-alpha`
    - `lower-latin`
    - `upper-alpha`
    - `upper-latin`
    - `arabic-indic`
    - `armenian`
    - `bengali`
    - `cambodian`
    - `cjk-earthly-branch`
    - `cjk-heavenly-stem`
    - `cjk-ideographic`
    - `devanagari`
    - `ethiopic-numeric`
    - `georgian`
    - `gujarati`
    - `gurmukhi`
    - `hebrew`
    - `hiragana`
    - `hiragana-iroha`
    - `japanese-formal`
    - `japanese-informal`
    - `kannada`
    - `katakana`
    - `katakana-iroha`
    - `khmer`
    - `korean-hangul-formal`
    - `korean-hanja-formal`
    - `korean-hanja-informal`
    - `lao`
    - `lower-armenian`
    - `malayalam`
    - `mongolian`
    - `myanmar`
    - `oriya`
    - `persian`
    - `simp-chinese-formal`
    - `simp-chinese-informal`
    - `tamil`
    - `telugu`
    - `thai`
    - `tibetan`
    - `trad-chinese-formal`
    - `trad-chinese-informal`
    - `upper-armenian`
    - `disclosure-open`
    - `disclosure-close`

- {{CSSxRef("grid-row-start")}}, {{CSSxRef("grid-row-end")}}, {{CSSxRef("grid-column-start")}}, {{CSSxRef("grid-column-end")}}, {{CSSxRef("grid-template-rows")}}, {{CSSxRef("grid-template-columns")}}
  - : `span` 値および `auto` 値を禁止しています。
- {{CSSxRef("view-transition-name")}}
  - : グローバル CSS 値 (`unset`, `initial`, `inherit`) および `none` の値を禁止しています。
- {{CSSxRef("will-change")}}
  - : グローバル CSS 値 (`unset`, `initial`, `inherit`) および `will-change`, `auto`, `scroll-position`, `contents` の値を禁止しています。

## 例

### 有効な識別子

```plain example-good
nono79            英字と数字の組み合わせ
ground-level      アルファベットとダッシュの組み合わせ
-test             ハイフンとそれに続く英字
_internal         アンダースコアとそれに続くアルファベット
\22 toto          Unicode 文字とそれに続くアルファベット
scooby\.doo       ピリオドが正しくエスケープされている
```

### 無効な識別子

```plain example-bad
34rem             数字で始まってはいけない
-12rad            ダッシュで始まって数字が続いてはいけない
scooby.doo        英数字、_、- 以外の文字はエスケープする必要がある
'scoobyDoo'       <string> になります
"scoobyDoo"       <string> になります
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

_このデータ型は実際の型ではありませんが、許可された値をシンプルに記述するのに役立つ便利な型です。ブラウザーの互換性についての情報はありません。_

## 関連情報

- [&lt;ident&gt;](/ja/docs/Web/CSS/Reference/Values/ident)
- [&lt;dashed-ident&gt;](/ja/docs/Web/CSS/Reference/Values/dashed-ident)

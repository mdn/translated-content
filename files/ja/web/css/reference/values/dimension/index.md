---
title: "`<dimension>` データ型"
short-title: <dimension>
slug: Web/CSS/Reference/Values/dimension
l10n:
  sourceCommit: c88e03530319b73272fd4f9a9f6ebe878f026004
---

**`<dimension>`** は [CSS](/ja/docs/Web/CSS) の[データ型](/ja/docs/Web/CSS/Reference/Values/Data_types)で、単位が付いた {{CSSxRef("&lt;number&gt;")}}（例: `10px`）を表します。

CSS では `<dimension>` を使用して、長さ ({{CSSxRef("&lt;length&gt;")}})、時間 ({{CSSxRef("&lt;time&gt;")}})、周波数 ({{CSSxRef("&lt;frequency&gt;")}})、解像度 ({{cssxref("resolution")}}) などの量を指定します。

## 構文

`<dimension>` は、{{CSSxRef("&lt;number&gt;")}} の直後に単位を表す識別子が続く構文です。単位の識別子では大文字と小文字を区別しません。

## 例

### 有効な寸法

```plain example-good
12px      12 ピクセル
1rem      1rem
1.2pt     1.2 ポイント
2200ms    2200 ミリ秒
5s        5 秒
200hz     200 ヘルツ
200Hz     200 ヘルツ（大文字と小文字を区別しない）
```

### 無効な寸法

```plain example-bad
12 px       単位は数値の直後に来る必要がある。
12"px"      単位は識別子であり、引用符で囲まない。
3sec        秒の単位は "s" と略記し、"sec" とはしない。
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [CSS データ型](/ja/docs/Web/CSS/Reference/Values/Data_types)
- [CSS を使用した HTML のスタイル付けの学習](/ja/docs/Learn_web_development/Core/Styling_basics)
- CSS の長さ ({{CSSxRef("&lt;length&gt;")}})、時間 ({{CSSxRef("&lt;time&gt;")}})、周波数 ({{CSSxRef("&lt;frequency&gt;")}})、解像度 ({{cssxref("resolution")}})

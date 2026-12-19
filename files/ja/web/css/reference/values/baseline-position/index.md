---
title: "`<baseline-position>` データ型"
short-title: <baseline-position>
slug: Web/CSS/Reference/Values/baseline-position
l10n:
  sourceCommit: aa92eb0b957d1e2a477faa21add93a5eb8c0ddc4
---

**`<baseline-position>`** は{{glossary("enumerated", "列挙型")}}の値型で、`first` または `last` の修飾子を伴う `baseline` 配置を表します。

## 関連するプロパティ

このデータ型は、次の CSS プロパティの値として使用できます。

- {{cssxref("align-content")}}
- {{cssxref("align-items")}}
- {{cssxref("align-self")}}
- {{cssxref("justify-items")}}
- {{cssxref("justify-self")}}
- {{cssxref("place-content")}}
- {{cssxref("place-items")}}
- {{cssxref("place-self")}}

## 構文

```plain
<baseline-position> = [ first | last ]? && baseline
```

## 値

`<baseline-position>` データ型は、次の一覧から選んだキーワード値で定義されます。

- `baseline`
  - : `first baseline` に計算されます。

- `first baseline`
  - : ボックスの最初のベースラインセットの配置ベースラインを、ベースライン共有グループの対応するベースラインに合わせます。

- `last baseline`
  - : ボックスの最後のベースラインセットの配置ベースラインを、ベースライン共有グループの対応するベースラインに合わせます。

## 解説

`<baseline-position>` 列挙型は、`baseline` 値に `first` または `last` の修飾子を任意で付けて指定します。`first` と `last` は、ボックスにベースライン配置の優先値を指定します。修飾子を省略すると、デフォルトは `first` です。

ベースライン配置は位置指定の一種で、共有配置コンテキスト（行内のセルなど）にある配置可能な特徴を、それぞれの配置ベースラインを揃えることで整列します。`justify-self` と `align-self` では、配置対象となる特徴はアイテムのマージンボックスです。`justify-content` と `align-content` では、配置を決めるコンテンツの特徴はレイアウトモードによって異なります。

ベースライン共有グループ内の要素の配置位置がベースライン配置によって完全には決まらない場合（つまり、ベースライン配置を維持したまま、各配置コンテナー内で要素を移動できる場合）、要素には代替配置が適用されます。代替配置は、ベースライン共有グループをその{{glossary("alignment container", "配置コンテナー")}}内で配置する場合にも使用されます。

- `baseline` と `first baseline` の代替配置は、自己配置の場合は `safe self-start`、コンテンツ分配の場合は `safe start` です。
- `last baseline` の代替配置は、自己配置の場合は `safe self-end`、コンテンツ分配の場合は `safe end` です。

## 仕様書

{{Specifications}}

## 関連情報

- このデータ型を使用するプロパティ: {{cssxref("align-content")}}, {{cssxref("align-items")}}, {{cssxref("align-self")}}, {{cssxref("justify-items")}}, {{cssxref("justify-self")}}, {{cssxref("place-content")}}, {{cssxref("place-items")}}, {{cssxref("place-self")}}
- その他のボックス配置データ型: {{cssxref("content-distribution")}}, {{cssxref("content-position")}}, {{cssxref("overflow-position")}}, {{cssxref("self-position")}}
- [CSS ボックス配置](/ja/docs/Web/CSS/Guides/Box_alignment)モジュール
- [CSS フレックスボックスレイアウト](/ja/docs/Web/CSS/Guides/Flexible_box_layout)モジュール
- [CSS グリッドレイアウト](/ja/docs/Web/CSS/Guides/Grid_layout)モジュール

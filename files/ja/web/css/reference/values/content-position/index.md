---
title: "`<content-position>` データ型"
short-title: <content-position>
slug: Web/CSS/Reference/Values/content-position
l10n:
  sourceCommit: c88e03530319b73272fd4f9a9f6ebe878f026004
---

**`<content-position>`** は{{glossary("enumerated", "列挙型")}}の値型で、{{cssxref("justify-content")}} および {{cssxref("align-content")}} プロパティと {{cssxref("place-content")}} 一括指定プロパティで使用され、ボックスのコンテンツをボックス内に配置します。

## 構文

```plain
<content-position> = center | start | end | flex-start | flex-end
```

## 値

`<content-position>` 列挙型の値型は、以下のキーワードのいずれかで指定します。

- `center`
  - : {{glossary("alignment subject", "配置対象物")}}を{{glossary("alignment container", "配置コンテナー")}}内で中央揃えします。
- `start`
  - : 配置対象物を配置コンテナーの先頭端にぴったりと揃えます。
- `end`
  - : 配置対象物を配置コンテナーの末尾端にぴったりと揃えます。
- `flex-start`
  - : フレックスレイアウトでは、配置対象物を、フレックスコンテナーの主軸の先頭側 (main-start) または交差軸の先頭側 (cross-start) の適切な方に対応する配置コンテナーの端に寄せて配置します。フレックスレイアウト以外のレイアウトモードでは、`start` と同一です。
- `flex-end`
  - : フレックスレイアウトでは、配置対象物を、フレックスコンテナーの主軸の末尾側 (main-end) または交差軸の末尾側 (cross-end) の適切な方に対応する配置コンテナーの端に寄せて配置します。フレックスレイアウト以外のレイアウトモードでは、`end` と同一です。

> [!NOTE]
> `left` および `right` キーワードは、`<content-position>` から除外されています。これらは `justify-*` プロパティ ({{cssxref("justify-content")}}, {{cssxref("justify-self")}}, {{cssxref("justify-items")}}) では有効な位置の配置値ですが、`align-*` プロパティ ({{cssxref("align-content")}}, {{cssxref("align-self")}}, {{cssxref("align-items")}}) では使用できないためです。代わりに、これらは `justify-*` プロパティの文法に明示的に含まれています。

## 仕様書

{{Specifications}}

## 関連情報

- このデータ型を使用するプロパティ: {{cssxref("align-content")}}, {{cssxref("justify-content")}}, {{cssxref("place-content")}}
- その他のボックス配置データ型: {{cssxref("baseline-position")}}, {{cssxref("content-distribution")}}, `content-position`, {{cssxref("overflow-position")}}, {{cssxref("self-position")}}
- [CSS ボックス配置](/ja/docs/Web/CSS/Guides/Box_alignment)モジュール
- [CSS フレックスボックスレイアウト](/ja/docs/Web/CSS/Guides/Flexible_box_layout)モジュール
- [CSS グリッドレイアウト](/ja/docs/Web/CSS/Guides/Grid_layout)モジュール

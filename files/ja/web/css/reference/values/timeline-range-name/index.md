---
title: "`<timeline-range-name>` データ型"
short-title: <timeline-range-name>
slug: Web/CSS/Reference/Values/timeline-range-name
l10n:
  sourceCommit: 4aba58b4ad2745a73054f60b6d649d8e29b7b44d
---

**`<timeline-range-name>`** は{{glossary("enumerated", "列挙型")}}のデータ型で、[ビュー進行タイムライン](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines)の中にある定義済みの名前付きタイムライン範囲のいずれかを表す CSS 識別子です。

`<timeline-range-name>` キーワード値は、[キーフレームセレクター](/ja/docs/Web/CSS/Reference/Selectors/Keyframe_selectors)と、次の個別指定プロパティおよび一括指定プロパティで使用されています。

- {{cssxref("animation-range-end")}}
- {{cssxref("animation-range-start")}}
- {{cssxref("animation-range")}} 一括指定
- {{cssxref("timeline-trigger-activation-range-end")}}
- {{cssxref("timeline-trigger-activation-range-start")}}
- {{cssxref("timeline-trigger-activation-range")}} 一括指定
- {{cssxref("timeline-trigger-active-range-end")}}
- {{cssxref("timeline-trigger-active-range-start")}}
- {{cssxref("timeline-trigger-active-range")}} 一括指定

## 構文

有効な `<timeline-range-name>` 値は次の通りです。

- `cover`
  - : 名前付きビュー進行タイムラインの全範囲を表します。主体要素の先頭側の境界線がスクロールポートのビュー進行可視範囲に初めて入る時点（進行度 `0%`）から、末尾側の境界線がその範囲から完全に出る時点（進行度 `100%`）までです。これは、[ビュー進行タイムライン](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines#ビュー進行タイムライン)のデフォルトの範囲です。
- `contain`
  - : [スクロールポート](/ja/docs/Glossary/Scroll_container#スクロールポート)内のビュー進行可視範囲に主体要素が完全に含まれる、または主体要素がその可視範囲を完全に覆う、ビュー進行タイムラインの範囲を表します。
    - 主体要素がスクロールポートより小さい場合は、主体要素がスクロールポートに初めて完全に収まる時点（進行度 `0%`）から、完全には収まらなくなる時点（進行度 `100%`）までの範囲になります。
    - 主体要素がスクロールポートより大きい場合は、主体要素がスクロールポート全体を初めて覆う時点（進行度 `0%`）から、スクロールポート全体を覆わなくなる時点（進行度 `100%`）までの範囲になります。

- `entry`
  - : ビュー進行タイムラインの中で、主体要素がスクロールポートに最初に進入し始める点から、完全に進入し終える点までの範囲を指定します。`0%` は `cover` 範囲の `0%` に相当します。`100%` は `contain` 範囲の `0%` に相当します。

- `exit`
  - : ビュー進行タイムラインの中で、主体要素がスクロールポートから最初に退出を始める点から、完全に退出する点までの範囲を示します。`0%` は `contain` 範囲の `100%` に相当します。`100%` は `cover` 範囲の `100%` に相当します。

- `entry-crossing`
  - : 主ボックスが末尾の境界線を横切る範囲を表します。この範囲の始点（進行度 0%）は、要素の主ボックスの先頭側の境界線がビュー進行可視範囲の末尾端と一致する時点です。範囲の終点（進行度 100%）は、要素の主ボックスの末尾側の境界線がビュー進行可視範囲の末尾端と一致する時点です。範囲の大きさは、スクロール方向における要素の主ボックスのサイズです。

- `exit-crossing`
  - : 主ボックスが先頭の境界線を横切る範囲を表します。この範囲の始点（進行度 0%）は、要素の主ボックスの先頭側の境界線がビュー進行可視範囲の先頭端と一致する時点です。範囲の終点（進行度 100%）は、要素の主ボックスの末尾側の境界線がビュー進行可視範囲の先頭端と一致する時点です。範囲の大きさは、スクロール方向における要素の主ボックスのサイズです。

- `scroll`
  - : ビュー進行タイムラインが定義されている{{glossary("scroll container", "スクロールコンテナー")}}の全範囲を表します。開始点（進行度 0%）と終了点（進行度 100%）は、そのビュー進行タイムラインの基盤となるスクロールコンテナーの先頭位置と末尾位置です。これは、[スクロール進行タイムライン](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines#スクロール進行タイムライン)のデフォルトの範囲です。

## 形式文法

{{CSSSyntaxRaw(`<timeline-range-name> = cover | contain | entry | exit | entry-crossing | exit-crossing | scroll`)}}

## 例

[ビュータイムライン範囲の可視化ツール](https://scroll-driven-animations.style/tools/view-timeline/ranges/)<sup>(英語)</sup>を参照してください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{cssxref("animation-range-start")}}, {{cssxref("animation-range-end")}}, {{cssxref("animation-range")}}
- {{cssxref("animation-timeline")}}
- {{cssxref("scroll-timeline")}}
- {{cssxref("view-timeline-inset")}}
- {{cssxref("animation-timeline/scroll", "scroll()")}}, {{cssxref("animation-timeline/view", "view()")}}
- [タイムライン範囲名を理解する](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timeline_range_names)
- [スクロール駆動アニメーションタイムライン](/ja/docs/Web/CSS/Guides/Scroll-driven_animations/Timelines)ガイド
- [CSS スクロール駆動アニメーション](/ja/docs/Web/CSS/Guides/Scroll-driven_animations)モジュール
- [CSS アニメーショントリガー](/ja/docs/Web/CSS/Guides/Animation_triggers)モジュール
- [ビュータイムライン範囲の可視化ツール](https://scroll-driven-animations.style/tools/view-timeline/ranges/)<sup>(英語)</sup>

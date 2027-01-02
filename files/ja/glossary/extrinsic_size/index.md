---
title: Extrinsic size （外在的サイズ）
slug: Glossary/Extrinsic_size
l10n:
  sourceCommit: 85fccefc8066bd49af4ddafc12c77f35265c7e2d
---

CSS において、要素の**外在的サイズ**は、そのレイアウトコンテキスト、つまり要素の内容とは無関係に要素の外側から課される制約によって決まります。これは、内容に基づく要素の {{glossary("intrinsic size", "固有サイズ")}} とは反対です。

外在的サイジングは、{{cssxref("width")}}、{{cssxref("height")}}、{{cssxref("block-size")}}、{{cssxref("inline-size")}}、{{cssxref("max-width")}}、{{cssxref("min-height")}} などの [CSS ボックスモデル](/ja/docs/Learn_web_development/Core/Styling_basics/Box_model) プロパティを使って要素のサイズを明示的に設定または制約するときに発生します。たとえば、`width: 200px` を設定すると、外在的サイズを指定したことになります。

パーセンテージ値も外在的です。要素の[包含ブロック](/ja/docs/Web/CSS/Guides/Display/Containing_block)を基準に計算されます。たとえば、`width: 50%` は、要素内のコンテンツにかかわらず、要素の幅が包含ブロックの幅の `50%` になることを意味します。

ブロックレベル要素は外在的にサイズが決まります。幅が指定されていない場合、ブロック要素のデフォルトの幅は `auto` で、これは包含ブロックの幅の `100%` に解決されます。

## 関連情報

- 関連する用語集の用語:
  - {{glossary("Intrinsic size")}}
- [CSS ボックスサイジング](/ja/docs/Web/CSS/Guides/Box_sizing) モジュール
- [CSS Box Sizing Module Level 3](https://drafts.csswg.org/css-sizing-3/#extrinsic) 仕様書

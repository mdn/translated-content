---
title: Reading order （読み取り順序）
slug: Glossary/Reading_order
l10n:
  sourceCommit: 85fccefc8066bd49af4ddafc12c77f35265c7e2d
---

**読み取り順序**とは、コンテンツにアクセスする順序のことです。たとえば、{{glossary("screen reader", "スクリーンリーダー")}}で読み上げられるときや、リンクやボタンをタブで移動するような順次ナビゲーション方法で移動するときの順序です。デフォルトでは、ウェブページの読み取り順序はドキュメントのソース順序によって定義されます。

一般に、ソース順序はコンテンツにとって意味のある読み取り順序を表すべきであり、これはコンテンツレイアウトの視覚的な順序にも反映されるべきです。しかし、視覚的な順序がソース順序とずれることがあります。たとえば、さまざまなデバイスやユーザーの要件に合わせて[メディアクエリー](/ja/docs/Web/CSS/Guides/Media_queries/Using)に基づいてドキュメントに異なるレイアウトを適用したり、[`tabindex`](/ja/docs/Web/HTML/Reference/Global_attributes/tabindex) でタブ順序を調整したりする場合です。

これらの変更はアクセシビリティの問題を引き起こすことがあります。たとえば、目が見えるスクリーンリーダーのユーザーがコンテンツをタブで移動するとき、スクリーンリーダーの順序が視覚的な順序と異なると、ユーザー体験が悪くなり、アクセシブルでなくなる可能性があります。読み取り順序は、コンテンツへのアクセス方法にかかわらず、すべてのユーザーにとって意味のあるものであるべきです。

## CSS で読み取り順序を変更する

要素の読み取り順序は {{cssxref("reading-flow")}} プロパティで変更でき、その要素の子アイテムに {{cssxref("reading-order")}} の値を設定することでさらに調整できます。

変更された読み取り順序を理解する上で、次の定義が重要です。

- 読み取りフローコンテナー
  - : {{cssxref("reading-flow")}} プロパティと {{cssxref("reading-order")}} プロパティに設定された値によって、読み取り順序が変更された要素。
- 読み取りフロー
  - : 読み取りフローコンテナーの子要素の、変更された読み取り順序。

## 関連情報

- {{cssxref("reading-flow")}}
- {{cssxref("reading-order")}}
- {{cssxref("flex-direction")}}
- {{cssxref("order")}}
- [`tabindex`](/ja/docs/Web/HTML/Reference/Global_attributes/tabindex)

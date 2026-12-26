---
title: Layout mode (レイアウトモード)
slug: Glossary/Layout_mode
l10n:
  sourceCommit: c26d4cc8e9b10c504587531c49fa82b7b646be18
---

**レイアウトモード**は、しばしば「レイアウト」とも呼ばれ、兄弟要素や祖先要素のボックスとの相互作用に基づいて、要素ボックスの位置とサイズを決定する [CSS](/ja/docs/Web/CSS) のアルゴリズムです。

レイアウトモードにはいくつかの種類があります。

- **[通常フローまたはフローレイアウト](/ja/docs/Web/CSS/Guides/Display/Flow_layout)**
  - : 通常フローから外す操作をしない限り、すべての要素は通常フローの一部です。通常フローには以下が含まれます。
    - **[ブロックレイアウト](/ja/docs/Web/CSS/Guides/Display/Block_and_inline_layout)**
      - : 段落などのボックスをレイアウトするためのものです。
    - **[インラインレイアウト](/ja/docs/Web/CSS/Guides/Inline_layout)**
      - : テキストなどのインラインアイテムをレイアウトするためのものです。

- **[表レイアウト](/ja/docs/Web/CSS/Guides/Table)**
  - : 表をレイアウトするためのものです。
- **浮動レイアウト**
  - : アイテムを左右のいずれかに配置し、残りのコンテンツを通常フロー内でアイテムの周囲に回り込ませるためのものです。
- **[位置指定レイアウト](/ja/docs/Web/CSS/Guides/Positioned_layout)**
  - : 他の要素との相互作用がほとんどない要素を配置するためのものです。
- **[段組みレイアウト](/ja/docs/Web/CSS/Guides/Multicol_layout)**
  - : 新聞のようにコンテンツを段にレイアウトするためのものです。
- **[フレックスボックスレイアウト](/ja/docs/Web/CSS/Guides/Flexible_box_layout)**
  - : スムーズにサイズ変更できる複雑なページをレイアウトするためのものです。
- **[グリッドレイアウト](/ja/docs/Web/CSS/Guides/Grid_layout)**
  - : 固定グリッドを基準に要素をレイアウトするためのものです。

> [!NOTE]
> すべての [CSS プロパティ](/ja/docs/Web/CSS/Reference)がすべてのレイアウトモードに適用されるわけではありません。多くのプロパティは 1 つまたは 2 つのレイアウトモードにのみ適用され、別のレイアウトモードに参加する要素に設定しても効果がありません。

## 関連情報

- [視覚整形モデル](/ja/docs/Web/CSS/Guides/Display/Visual_formatting_model)
- [CSS 表示方法](/ja/docs/Web/CSS/Guides/Display)モジュール

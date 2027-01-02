---
title: Grid Axis (グリッド軸)
slug: Glossary/Grid_Axis
l10n:
  sourceCommit: 85fccefc8066bd49af4ddafc12c77f35265c7e2d
---

CSS グリッドレイアウトはコンテンツを**行**と**列**でレイアウトできるようにする二次元のレイアウト方式です。したがって、すべてのグリッドには**ブロック軸（列軸）**と**インライン軸（行軸）**の 2 つの軸があります。

アイテムはこれらの軸に沿って、[ボックス配置仕様書](/ja/docs/Web/CSS/Guides/Box_alignment)で定義されているプロパティを使用して配置、位置指定することができます。

**インライン軸**（行軸、主軸とも呼ばれます）は通常のテキストが流れる方向です。**ブロック軸**（列軸、交差軸とも呼ばれます）はテキストのブロックをレイアウトする軸です。これらの軸の物理的な方向は、文書の[書字方向](/ja/docs/Web/CSS/Guides/Grid_layout/Logical_values_and_writing_modes)によって変更されます。

例えば、左から右、上から下に書く（一般的な英語の散文のような）場合、個々の文字は左から右へと進むインライン軸に沿って配置されます。

![CSS グリッドレイアウトのインライン軸を示す図。](7_inline_axis.png)

テキストが複数行ある場合、これらの行は上から下へ進むブロック軸に沿って配置されます。

![CSS グリッドレイアウトのブロック軸を示す図。](7_block_axis.png)

## 関連情報

- [グリッドレイアウトの基本概念](/ja/docs/Web/CSS/Guides/Grid_layout/Basic_concepts)
- [グリッドレイアウトのボックス配置](/ja/docs/Web/CSS/Guides/Box_alignment/In_grid_layout)
- [グリッド、論理的な値、書字方向](/ja/docs/Web/CSS/Guides/Grid_layout/Logical_values_and_writing_modes)

---
title: Computationally independent (計算上独立)
slug: Glossary/Computationally_independent
l10n:
  sourceCommit: 06a95119a227e3359291881df04b52fe97774f75
---

プロパティの値は、その要素におけるプロパティの値と、CSS では変更できない「グローバルな」情報だけを用いて[計算値](/ja/docs/Web/CSS/Guides/Cascade/Property_value_processing#computed_value)に変換できる場合、**計算上独立 (computationally independent)** であるといいます。

たとえば、`5px` は計算上独立です。計算値に変換しても変わらないからです。`2cm` や `1in` のような他の[絶対長単位](/ja/docs/Web/CSS/Reference/Values/length#absolute_length_units)も計算上独立です。これらを変換する際に頼るのは、`1in` は常に `96px` であるという「グローバルな」知識だけで、これは CSS では変更できないからです。

一方、`3em`、`45ch`、`30vi` のような[相対長単位](/ja/docs/Web/CSS/Reference/Values/length#relative_length_units)は計算上独立ではありません。フォントサイズやビューポートのサイズに依存するからです。{{cssxref("var()")}} 関数を含む値も同様で、カスタムプロパティの値に依存します。

## 関連情報

- {{cssxref("@property/initial-value", "initial-value")}} `@property` 記述子
- [Computationally independent](https://drafts.css-houdini.org/css-properties-values-api-1/#computationally-independent) — CSS Properties and Values API Level 1 仕様書
- [CSS カスタムプロパティの登録](/ja/docs/Web/CSS/Guides/Properties_and_values_API/Registering_properties)

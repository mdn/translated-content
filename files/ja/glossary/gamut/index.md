---
title: Gamut (色域)
slug: Glossary/Gamut
l10n:
  sourceCommit: 5ba55a6939c0aaf988fc4d34ad7e51c52373a2a6
---

**色域** (gamut) とは、色の集合の一部で、通常はディスプレイや印刷機器が表現できる色の範囲を指します。

いかなるディスプレイやプリンターでも、人間の目が知覚できるあらゆる範囲の色を表現することはできません。機器の*色域*とは、その機器が対応する色の集合のことを指します。

伝統的にウェブ開発では、_[sRGB](https://ja.wikipedia.org/wiki/SRGB)_ (Standard Red-Green-Blue) という色域だけが用いられていました。sRGB では、それぞれの色が 3 バイトで記述され、各バイトはそれぞれの原色を表しています。しかし、広色域モニターやプロ向けのプリンターが対応する、より広い範囲の色はこの色域では表現できません。

2021 年以降、各ブラウザーは映画産業で広く用いられる _[Display-P3](/ja/docs/Glossary/Color_space#display-p3)_ や _[rec2020](/ja/docs/Glossary/Color_space#rec2020)_ など、ほかの色域を扱う機能も提供するようになりました。

開発者は、より広い色域に対応する機器向けに、{{cssxref("@media/color-gamut")}} [メディア特性](/ja/docs/Web/CSS/Guides/Media_queries/Using)を使って異なる色のセットを定義できます。そうした機器では、RGB 色域外の色を専用の CSS 関数で記述できます。例えば、{{cssxref("color_value/lch")}} を使えば LCH 円筒座標系を使用でき、{{cssxref("color_value/lab")}} を使えば Lab 座標系を使用できます。

## 関連情報

- [色域](https://ja.wikipedia.org/wiki/%E8%89%B2%E5%9F%9F) （ウィキペディア）

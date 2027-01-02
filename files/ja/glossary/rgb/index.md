---
title: RGB
slug: Glossary/RGB
l10n:
  sourceCommit: 5ba55a6939c0aaf988fc4d34ad7e51c52373a2a6
---

**RGB** は、赤、緑、青という 3 つの基本要素（またはチャンネル）を混ぜ合わせて色を表すカラーモデルです。このモデルでは色を 3 つの数値の並び（通常は 0.0 から 1.0、または 0 から 255）で表します。各数値は、最終的な色を決定する際の各原色の強度（または寄与度）を示します。

RGB 値単独では意味を持ちません。色空間内で 3 つの構成要素がどのように相互作用して色を定義するかは、カラーモデルが決めます。図で表すと、三次元の格子または立方体の中の 1 点が 1 つの色を表します。それぞれの次元（または軸）は異なるチャンネルに対応します。RGB カラーモデルは、色空間の立方体座標系、すなわちデカルト座標系です。

![赤、緑、青の各軸を持つ立方体として表した RGB カラーモデル](rgb_color_cube.png)

ウェブでは、RGB 値の基礎となる色空間は sRGB（Standard RGB、標準 RGB）で、各 RGB 構成要素は 0 から 1 の範囲の数値です。

`sRGB` は[いくつかある RGB 色空間](/ja/docs/Glossary/Color_space#rgb_color_spaces)のうちの 1 つにすぎません。他の RGB 色空間、例えば Adobe RGB 色空間は sRGB 色空間よりも広い{{glossary("gamut","色域")}}を表現できます。sRGB と Adobe RGB では座標が異なります。

色の RGB 構成要素を表す方法はさまざまです。{{Glossary("CSS")}} では、24 ビット整数の [16 進数表記](/ja/docs/Web/CSS/Reference/Values/hex-color)（例えば、`#add8e6` は水色）や、{{cssxref("color_value/rgb")}} を使う関数記法を利用できます。後者では、3 つのパーセント値、または `0` から `255` までの数値 3 つ（例えば、`rgb(46 139 87)` は緑）を指定します。CSS では {{cssxref("color_value/color")}} 関数で `srgb`、`srgb-linear`、`a98-rgb`、`prophoto-rgb` の色空間も使用できます。

`sRGB` {{glossary("color space", "色空間")}}を表す色モデルは RGB だけではありません。円筒座標系の色モデル、たとえば [`HSL`](/ja/docs/Web/CSS/Reference/Values/color_value/hsl)（色相-彩度-明度）や [`HWB`](/ja/docs/Web/CSS/Reference/Values/color_value/hwb)（色相-白色度-黒色度）なども、ウェブ上の `sRGB` 色を表すために使われます。

## 関連情報

- {{cssxref("&lt;color&gt;")}} CSS データ型
- [ColorAide: sRGB color space](https://facelessuser.github.io/coloraide/colors/srgb/)<sup>(英語)</sup>
- [RGB](https://ja.wikipedia.org/wiki/RGB) - ウィキペディア
- [sRGB](https://ja.wikipedia.org/wiki/SRGB) - ウィキペディア
- [Adobe RGB color space](https://en.wikipedia.org/wiki/Adobe_RGB_color_space)<sup>(英語)</sup> - Wikipedia

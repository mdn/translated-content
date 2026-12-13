---
title: Device pixel （デバイスピクセル）
slug: Glossary/Device_pixel
l10n:
  sourceCommit: 2547f622337d6cbf8c3794776b17ed377d6aad57
---

**デバイスピクセル**は、隣接するピクセルとは独立してフルカラーを表示できる最小の物理的な表示単位です。ディスプレイ（モニターや携帯電話の画面など）の最小の物理単位であり、_ハードウェアピクセル_や_物理ピクセル_とも呼ばれます。各デバイスピクセルは、ディスプレイの出力を構成する個々のドットです。デバイスピクセルは固定されており、ビューポートや CSS に基づいて拡大縮小することはありません。

デバイスピクセルは密度に依存し、ディスプレイの解像度によって異なります。デバイスピクセル比 (_device-pixel-ratio_) は、そのディスプレイにおける物理デバイスピクセルの解像度と CSS ピクセルの解像度の比率です。通常は {{glossary("CSS pixel", "CSS ピクセル")}}とは異なります。CSS ピクセルは、CSS の 1 インチの正確に 1/96 と定義された絶対的な長さです。Hi-DPI と見なされるデバイスは、同じ物理領域内に CSS ピクセル 1 つに対して複数のデバイスピクセルを持ち、低 DPI のデバイスは 1 対 1 未満の比率です。

## 関連情報

- CSS の {{cssxref("&lt;resolution&gt;")}} データ型
- CSS の {{cssxref("@media/resolution", "resolution")}} @media 特性
- CSS の {{cssxref("image-resolution")}} プロパティ
- {{domxref("Window.devicePixelRatio")}} API

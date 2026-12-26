---
title: Delta (デルタ)
slug: Glossary/Delta
l10n:
  sourceCommit: 2547f622337d6cbf8c3794776b17ed377d6aad57
---

**デルタ**は、2 つの値または状態の差分を表す用語です。

名前の由来はギリシャ文字の Δ (delta) で、ラテン文字の _D_ に相当します。デルタは、文字 Δ を「差分」の略記として用いることを指します。

デルタという用語は、物理的または仮想的なオブジェクトの速度、位置、加速度の変化を表すときによく使われます。また、音の大きさまたは周波数の変化を表すときにも使われます。

例えば、画面上のオブジェクトが左から右へ移動した距離を説明するときには、_delta x_ または _Δx_ という用語が使われます。

同様に、新しい _X_ の値とその古い値が与えられた場合、デルタは次のように計算できます。

```js
let deltaX = newX - oldX;
```

より一般的には、デルタを受け取り、それを使って保存しておいた以前の状態を更新します。

```js
let newX = oldX + deltaX;
```

例えば、マウスホイールイベントでは、{{domxref("WheelEvent")}} の {{domxref("WheelEvent.deltaX", "deltaX")}}、{{domxref("WheelEvent.deltaY", "deltaY")}}、{{domxref("WheelEvent.deltaZ", "deltaZ")}} プロパティから、直前のイベントからのホイールの移動量を取得できます。

---
title: "TransitionEvent: animation プロパティ"
short-title: animation
slug: Web/API/TransitionEvent/animation
l10n:
  sourceCommit: 513146a616213fee548fdcf72dc1359030eb3395
---

{{APIRef("CSSOM")}}

**`animation`** は、{{domxref("TransitionEvent")}} インターフェイスの読み取り専用プロパティで、イベントに関連付けられたアニメーションを表します。

## 値

関連付けられたアニメーションを表す {{domxref("CSSTransition")}} オブジェクトです。該当するオブジェクトがない場合は `null` です。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [CSS トランジションの使用](/ja/docs/Web/CSS/Guides/Transitions/Using)
- CSS プロパティ: {{cssxref("transition")}}, {{cssxref("transition-delay")}},
  {{cssxref("transition-duration")}}, {{cssxref("transition-property")}},
  {{cssxref("transition-timing-function")}}
- CSS アットルール: {{cssxref("@starting-style")}}
- 所属先の {{domxref("TransitionEvent")}} インターフェイス。

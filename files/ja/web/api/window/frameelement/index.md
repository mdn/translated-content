---
title: "Window: frameElement プロパティ"
short-title: frameElement
slug: Web/API/Window/frameElement
l10n:
  sourceCommit: ae380dd2b211ab497e064d4074ff81e71cb91a00
---

{{ApiRef("HTML DOM")}}

**`frameElement`** は {{domxref("Window")}} インターフェイスの読み取り専用プロパティで、（{{HTMLElement("iframe")}} や {{HTMLElement("object")}} のような）ウィンドウが埋め込まれた要素を返します。

> [!NOTE]
> プロパティは名前にかかわらず、これは {{HTMLElement("object")}}、{{HTMLElement("iframe")}}、{{HTMLElement("embed")}} を含むすべての埋め込みポイント内に埋め込まれた文書を対象に動作します。

## 値

ウィンドウが埋め込まれている要素。
ウィンドウが別の文書に埋め込まれていない場合、または埋め込まれている文書の{{glossary("origin", "オリジン")}}が異なる場合、値は [`null`](/ja/docs/Web/JavaScript/Reference/Operators/null) になります。

## 例

```js
const frameEl = window.frameElement;
// 埋め込みの場合、要素の URL が 'http://mozilla.org/' に変わります。
if (frameEl) {
  frameEl.src = "https://mozilla.org/";
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{domxref("window.frames")}} は、現在のウィンドウの直接のサブフレームを一覧する、配列のようなオブジェクトを返します。
- {{domxref("window.parent")}} は、子ウィンドウの`frameElement`を含むウィンドウである、親ウィンドウを返します。

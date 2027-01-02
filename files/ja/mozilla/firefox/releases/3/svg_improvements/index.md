---
title: Firefox 3 における SVG の改良
slug: Mozilla/Firefox/Releases/3/SVG_improvements
l10n:
  sourceCommit: 1d3d0c10ebf5c8c55f75b9adce74d1e5001866c6
---

Firefox 3 では、以前のバージョンよりも [スケーラブルベクターグラフィックス](/ja/docs/Web/SVG) (SVG) への対応が改善されました。これらの機能については他の記事で説明されていますが、この記事では Firefox 3 で追加された機能を簡単に確認できるよう一覧にまとめています。

- [`foreignObject`](/ja/docs/Web/SVG/Reference/Element/foreignObject) 要素に対応しました（[Firefox バグ 326966](https://bugzil.la/326966)）。
- [`pattern`](/ja/docs/Web/SVG/Reference/Element/pattern) 要素に対応しました。
- [`mask`](/ja/docs/Web/SVG/Reference/Element/mask) 要素に対応しました。
- SVG 1.1 のすべての[フィルター](/ja/docs/Web/SVG/Tutorials/SVG_from_scratch/Filter_effects)に対応しました。
  - `filter`
  - `feDistantLight`
  - `fePointLight`
  - `feSpotLight`
  - `feBlend`
  - `feColorMatrix`
  - `feConvolveMatrix`
  - `feComponentTransfer`, `feFuncR`, `feFuncG`, `feFuncB`, `feFuncA`
  - `feComposite`
  - `feConvolveMatrix`
  - `feDiffuseLighting`
  - `feDisplacementMap`
  - `feDistantLight`
  - `feFlood`
  - `feGaussianBlur`
  - `feImage`
  - `feMerge`, `feMergeNode`
  - `feMorphology`
  - `feOffset`
  - `fePointLight`
  - `feSpecularLighting`
  - `feTurbulence`
  - `feTile`

- SVG の `<a>` 要素の処理に関するいくつかのバグが修正されました。[Firefox バグ 267664](https://bugzil.la/267664)、[WebKit バグ 268135](https://bugzil.la/268135)、[WebKit バグ 316248](https://bugzil.la/316248)、[WebKit バグ 317270](https://bugzil.la/317270)、[WebKit バグ 320724](https://bugzil.la/320724)を参照してください。
- 次の SVG DOM メソッドが実装されました: `getNumberOfChars()`、`getComputedTextLength()`、`getSubStringLength()`、`getStartPositionOfChar()`、`getEndPositionOfChar()`、`getRotationOfChar()`、`getCharNumAtPosition()`。
- [`xml:space`](/ja/docs/Web/SVG/Reference/Attribute/xml:space) 属性に対応しました。
- `fill` と `stroke` の代替値に対応しました。
- 長さの指定に `em` と `ex` の単位を使用できるようになりました（[Firefox バグ 305859](https://bugzil.la/305859)）。

## 関連情報

- [SVG](/ja/docs/Web/SVG)
- [Firefox 3 開発者向けリリースノート](/ja/docs/Mozilla/Firefox/Releases/3)

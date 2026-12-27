---
title: Selection
slug: Web/API/Selection
l10n:
  sourceCommit: 3869033353873623537ef2d810c1406a7299b49c
---

{{APIRef("Selection API")}}

**`Selection`** オブジェクトは、ユーザーが選択したテキストの範囲、またはキャレットの現在の位置を表します。各文書 ({{domxref("document")}}) には一意の選択オブジェクトが関連付けられており、これを {{DOMxRef("document.getSelection()")}} または {{domxref("window.getSelection()")}} によって取得してから、確認や変更を行うことができます。

選択に関連する一般的な概念については、[選択 API](/ja/docs/Web/API/Selection_API) を参照してください。

## インスタンスプロパティ

- {{DOMxRef("Selection.anchorNode")}} {{ReadOnlyInline}}
  - : 選択範囲を開始する {{DOMxRef("Node")}} を返します。選択範囲が文書内に存在しない場合（例：クリックされなかった iframe）には `null` を返すことがあります。
- {{DOMxRef("Selection.anchorOffset")}} {{ReadOnlyInline}}
  - : 選択部分のアンカーの `anchorNode` 内でのオフセットを表す値を返します。 `anchorNode` がテキストノードであった場合、これはアンカーに先行する anchorNode 内の文字数です。 `anchorNode` が要素であった場合、これはアンカーに先行する `anchorNode` の子ノードの数です。
- {{DOMxRef("Selection.direction")}} {{ReadOnlyInline}}
  - : 現在の選択範囲の方向を表す文字列。
- {{DOMxRef("Selection.focusNode")}} {{ReadOnlyInline}}
  - : 選択範囲が終了する {{DOMxRef("Node")}} を返します。選択範囲が文書内に存在しない場合（例えば、クリックされなかった iframe 内の場合）には `null` を返すことがあります。
- {{DOMxRef("Selection.focusOffset")}} {{ReadOnlyInline}}
  - : 選択部分のフォーカスの `focusNode` 内でのオフセットを表す値を返します。 `focusNode` がテキストであった場合、これは `focusNode` 内でフォーカスに先行する文字数です。 `focusNode` が要素であった場合、フォーカスの前にある `focusNode` の子ノードの数を表します。
- {{DOMxRef("Selection.isCollapsed")}} {{ReadOnlyInline}}
  - : 選択範囲の始点と終点が同じ位置にあるかどうかを示す論理値を返します。
- {{DOMxRef("Selection.rangeCount")}} {{ReadOnlyInline}}
  - : 選択範囲に含まれる範囲の数を返します。
- {{DOMxRef("Selection.type")}} {{ReadOnlyInline}}
  - : 現在の選択部分の型を記述した文字列を返します。

## インスタンスメソッド

- {{DOMxRef("Selection.addRange()")}}
  - : {{DOMxRef("Range")}} オブジェクトを選択範囲に追加します。
- {{DOMxRef("Selection.collapse()")}}
  - : 現在の選択範囲をこの点まで折りたたみます。
- {{DOMxRef("Selection.collapseToEnd()")}}
  - : 選択範囲を終端まで折りたたみます。
- {{DOMxRef("Selection.collapseToStart()")}}
  - : 選択範囲を先頭まで折りたたみます。
- {{DOMxRef("Selection.containsNode()")}}
  - : あるノードが選択範囲に含まれるかどうかを示します。
- {{DOMxRef("Selection.deleteFromDocument()")}}
  - : 選択部分の内容を文書から削除します。
- {{DOMxRef("Selection.empty()")}}
  - : 選択範囲をすべて削除し、{{domxref("Selection.anchorNode", "anchorNode")}} および {{domxref("Selection.focusNode","focusNode")}} プロパティの値を `null` に設定し、何も選択されていない状態にします。
- {{DOMxRef("Selection.extend()")}}
  - : 選択範囲のフォーカスをこの点に移動させる。
- {{DOMxRef("Selection.getComposedRanges()")}}
  - : {{DOMxRef("StaticRange")}} オブジェクトの配列を返します。各オブジェクトは、シャドウ DOM の境界を越える可能性のある選択範囲を表します。
- {{DOMxRef("Selection.getRangeAt()")}}
  - : 現在選択されている範囲のうちの一つを表す {{DOMxRef("Range")}} オブジェクトを返します。
- {{DOMxRef("Selection.modify()")}}
  - : 現在の選択範囲を変更します。
- {{DOMxRef("Selection.removeRange()")}}
  - : 選択範囲から範囲を削除します。
- {{DOMxRef("Selection.removeAllRanges()")}}
  - : 選択範囲からすべての範囲を削除します。
- {{DOMxRef("Selection.selectAllChildren()")}}
  - : 指定されたノードのすべての子ノードを選択範囲に追加します。
- {{DOMxRef("Selection.setBaseAndExtent()")}}
  - : 指定した 2 つの DOM ノードのすべてまたは一部、およびそれらの間にあるコンテンツを含む範囲を選択範囲に設定します。
- {{DOMxRef("Selection.setPosition()")}}
  - : 現在の選択範囲を 1 点に集約します。
- {{DOMxRef("Selection.toString()")}}
  - : 選択オブジェクトが現在表現している文字列、すなわち現在選択されている文字列を返します。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- {{DOMxRef("Window.getSelection")}}, {{DOMxRef("Document.getSelection")}}, {{DOMxRef("Range")}}
- 選択関連イベント: {{domxref("Document/selectionchange_event", "selectionchange")}} および {{domxref("Node/selectstart_event", "selectstart")}}
- HTML の input は、選択範囲を操作するための、よりシンプルなヘルパー API を提供しています。（{{DOMxRef("HTMLInputElement.setSelectionRange()")}} を参照）
- {{DOMxRef("Document.activeElement")}}, {{DOMxRef("HTMLElement.focus")}}, {{DOMxRef("HTMLElement.blur")}}

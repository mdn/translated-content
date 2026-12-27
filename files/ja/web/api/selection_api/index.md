---
title: 選択 API
slug: Web/API/Selection_API
l10n:
  sourceCommit: 3869033353873623537ef2d810c1406a7299b49c
---

{{DefaultAPISidebar("Selection API")}}

> [!NOTE]
> この API は[ウェブワーカー](/ja/docs/Web/API/Web_Workers_API)では使用できません ({{domxref("WorkerNavigator")}} 経由では公開されません)。

**選択 API** により、制作者はユーザーが選択した文書の部分にアクセスしたり操作したりすることができます。

この API には、次の機能があります。

- 現在選択されているノードにアクセスする
- 選択範囲を拡張、縮小、または文書内の別の部分に変更する
- 現在の選択範囲の一部を DOM から削除する
- 選択が開始または変更されたことを示すイベントに反応する

## 概念と使用方法

選択操作は、次のように行われます。

- 最初に、文書内のどこかでマウスボタンを押します。この位置が選択範囲の**アンカー**です。ユーザーがマウスまたはキーボードを使用して選択範囲を変更すると、アンカーは移動しません。
- ボタンを押したまま、別の位置（アンカーから始まるフォーカス）がマウスまたはキーボードによって文書内を移動します。

  > [!NOTE]
  > これは、{{DOMxRef("document.activeElement")}} が返す文書内のフォーカスされた要素とは異なります。

- マウスボタンを離すと、選択範囲が確定します。フォーカスはマウスボタンが離された位置になります。

選択範囲は常に文書内の連続した部分であり、{{domxref("Range")}} オブジェクトで表されます。Range は、ノード全体だけでなく、テキストノードの一部などノードの一部分を含むことがあります。対応するブラウザーでは、選択範囲に複数の Range を含めることもできます。

それぞれの {{domxref("Range")}} オブジェクトには 2 つの境界点があります。ツリー順で先に現れる境界点を「開始点」、もう一方を「終了点」と呼びます。選択範囲は前方向（例えば、左から右へ読む文書で、同じ行を右方向にマウスをドラッグする場合）または後方向に作成できるため、開始点にはアンカーまたはフォーカスのいずれかが入り、終了点も同様です。

### 選択範囲の文字列表現

JavaScript では、オブジェクトが文字列を期待する関数 ({{Domxref("window.alert()")}} や {{Domxref("document.write()")}} など) に渡されると、そのオブジェクトの {{jsxref("Object/toString", "toString()")}} メソッドが呼び出され、その返値が関数に渡されます。
そのため、ほかの関数で使用した場合、オブジェクトでありながら文字列であるかのように見えることがあります。

```js
const selection = window.getSelection();
alert(selection); // 文字列を表示
```

ただし、すべての関数が自動的に `toString()` を呼び出すわけではありません。
`Selection` オブジェクトを文字列に変換するには、その `toString()` メソッドを直接呼び出します。

```js
const selectedText = selection.toString();
```

### 選択範囲の複数の範囲

仕様では、{{domxref("Selection")}} オブジェクトが保持できる {{domxref("Range")}} は最大 1 つであり、次のようにアクセスします。

```js
const selObj = window.getSelection();
const range = selObj.getRangeAt(0);
```

ただし、`Selection` インターフェイスは複数の Range を保持できるように設計されました。[選択 API の仕様](https://w3c.github.io/selection-api/#h-note-13)によると、選択 API は当初 Netscape により作成され、複数の Range を許可していましたが、多くのバグがあったため、この機能は意図的に制限されました。それでも Firefox には複数選択範囲の完全な機能が残っており、Firefox ではプログラムによって複数の Range を追加または削除できるほか、<kbd>Ctrl</kbd>/<kbd>Cmd</kbd> キーを押しながら複数の Range を選択できます。

### 選択と入力フォーカス

選択と入力フォーカス（{{DOMxRef("Document.activeElement")}} で示される）の関係は、ブラウザーによって複雑で異なります。ブラウザー間で互換性のあるコードでは、別々に処理する方がよいでしょう。

現在、Safari と Chrome は（Firefox と異なり）、プログラムによって選択範囲を変更すると、選択範囲を含む要素にフォーカスします。将来変更される可能性があります ([W3C バグ 14383](https://www.w3.org/Bugs/Public/show_bug.cgi?id=14383)、[WebKit バグ 38696](https://webkit.org/b/38696) を参照)。

### 編集ホストのフォーカス変更に関する選択 API の挙動

編集ホストとは、編集可能な要素です（例えば、[`contenteditable`](/ja/docs/Web/HTML/Reference/Global_attributes/contenteditable) が設定された HTML 要素、または {{DOMxRef("Document.designMode", "designMode")}} が有効な文書の HTML 子要素）。選択 API には、特定のメソッドが呼ばれた後に編集ホストのフォーカスの挙動がどう変わるかを定める、ブラウザー間で共通の挙動があります。

> [!NOTE]
> {{HTMLElement("input")}} 要素と {{HTMLElement("textarea")}} 要素は編集ホストではありません。それらの選択範囲は {{domxref("HTMLInputElement.setSelectionRange()")}} などのメソッドで管理され、選択 API およびここで説明する挙動とは関係ありません。

挙動は次の通りです。

1. 編集ホスト外にあった直前の選択範囲が、編集ホスト内の選択範囲になると、編集ホストがフォーカスを取得します。
2. 選択 API のメソッドが呼ばれ、編集ホスト内に新しい選択範囲が作成されます。
3. フォーカスが編集ホストに移ります。

> [!NOTE]
> 選択 API のメソッドは、編集ホスト以外のフォーカス可能な要素（例えば {{HTMLElement("a")}}）にはフォーカスを移動できません。

上記の挙動は、次のメソッドを使用して選択範囲を作成した場合に適用されます。

- {{DOMxRef("Selection.collapse()")}}
- {{DOMxRef("Selection.collapseToStart()")}}
- {{DOMxRef("Selection.collapseToEnd()")}}
- {{DOMxRef("Selection.extend()")}}
- {{DOMxRef("Selection.selectAllChildren()")}}
- {{DOMxRef("Selection.addRange()")}}
- {{DOMxRef("Selection.setBaseAndExtent()")}}

また、次のメソッドを使用して {{DOMxRef("Range")}} を変更した場合にも適用されます。

- {{DOMxRef("Range.setStart()")}}
- {{DOMxRef("Range.setEnd()")}}
- {{DOMxRef("Range.setStartBefore()")}}
- {{DOMxRef("Range.setStartAfter()")}}
- {{DOMxRef("Range.setEndBefore()")}}
- {{DOMxRef("Range.setEndAfter()")}}
- {{DOMxRef("Range.collapse()")}}
- {{DOMxRef("Range.selectNode()")}}
- {{DOMxRef("Range.selectNodeContents()")}}

## インターフェイス

- {{domxref("Selection")}}
  - : ユーザーが選択した文書の部分またはキャレットの現在位置を表すインターフェイスです。

## 他のインターフェイスへの拡張

### Window

- {{domxref("Window/getSelection()", "Window.getSelection()")}}
  - : 現在の選択範囲、またはキャレットの現在の位置を表す `Selection` オブジェクトを返すメソッドです。

### Document

- {{domxref("Document/getSelection()", "Document.getSelection()")}}
  - : 現在の選択範囲、またはキャレットの現在の位置を表す `Selection` オブジェクトを返すメソッドです。
- {{domxref("Document/selectionchange_event", "selectionchange")}}
  - : 現在の選択範囲が変更されたとき発火するイベントです。

### Node

- {{domxref("Node/selectstart_event", "selectstart")}}
  - : ユーザーが新しく選択を開始したとき発火するイベントです。

## 仕様書

{{Specifications}}

---
title: "ProcessingInstruction: ProcessingInstruction() コンストラクター"
short-title: ProcessingInstruction()
slug: Web/API/ProcessingInstruction/ProcessingInstruction
l10n:
  sourceCommit: b449f4c0a3d1a9cf33ac0c49c685cbf000cc829e
---

{{APIRef("DOM")}}

**`ProcessingInstruction()`** コンストラクターは、新しい {{domxref("ProcessingInstruction")}} オブジェクトのインスタンスを作成します。

## 構文

```js-nolint
new ProcessingInstruction(target, data)
```

### 引数

- `target`
  - : 処理命令の対象となるアプリケーションを表す文字列です。
- `data`
  - : `target` の後に指定し、処理命令が保持する情報を含む文字列です。内容は任意ですが、処理命令を閉じる文字列なので `?>` を含めることはできません。

### 返値

処理命令は、その名のとおり、文書の処理方法を指定する命令です。XML 文書用のスタイルシートや、HTML 文書用のプレースホルダー、その他の処理命令を含めることができます。

ブラウザー内部で使用する場合は、新しい {{domxref("ProcessingInstruction")}} オブジェクトが返されます。

開発者は `ProcessingInstruction()` コンストラクターを直接呼び出して新しい `ProcessingInstruction` インスタンスを作成することはできず、代わりに {{domxref("document.createProcessingInstruction()")}} メソッドを使用する必要があります。`ProcessingInstruction()` コンストラクターを直接呼び出すと、"illegal constructor" エラーが発生します。

### 例外

- `InvalidCharacterError` {{domxref("DOMException")}}
  - : 次のいずれかに該当する場合に発生します。
    - [`target`](#target) の値が有効な [XML 名](https://www.w3.org/TR/xml/#dt-name)ではない場合。例えば、数字、ハイフン、ピリオドで始まる場合や、英数字、アンダースコア、ハイフン、ピリオド以外の文字を含む場合です。
    - _処理命令の終了シーケンス_ (`?>`) が [`data`](#data) の値に含まれる場合。

- {{jsxref("TypeError")}}
  - : 直接使用したとき、メッセージ `"Illegal constructor"` とともに発生します。

## 例

```js
const doc = new DOMParser().parseFromString("<foo />", "application/xml");
const pi = doc.createProcessingInstruction(
  "xml-stylesheet",
  'href="mycss.css"',
);
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [document.createProcessingInstruction()](/ja/docs/Web/API/Document/createProcessingInstruction)
- [DOM API](/ja/docs/Web/API/Document_Object_Model)

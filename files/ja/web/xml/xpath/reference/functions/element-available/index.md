---
title: element-available
slug: Web/XML/XPath/Reference/Functions/element-available
l10n:
  sourceCommit: 636b90011532e3fd2cf9333aaf1754fdc8de7938
---

`element-available` 関数は要素が利用可能かどうかを判定し、`true` または `false` を返します。

## 構文

```plain
element-available( QName )
```

### 引数

- `QName`
  - : 有効な QName に評価される必要があります。QName は、式のスコープ内の名前空間宣言を使用して展開名に展開されます。

### 返値

展開名が命令の名前である場合に限り true を返します。展開名の名前空間 URI が XSLT 名前空間 URI と等しい場合、XSLT で定義された要素を参照します。それ以外の場合は拡張要素を参照します。展開名の名前空間 URI がヌルの場合、element-available 関数は false を返します。

## 仕様書

[XSLT 1.0 15](https://www.w3.org/TR/xslt-10/#function-element-available)<sup>(英語)</sup>

## Gecko の対応

対応済み。

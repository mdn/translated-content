---
title: round
slug: Web/XML/XPath/Reference/Functions/round
l10n:
  sourceCommit: 636b90011532e3fd2cf9333aaf1754fdc8de7938
---

`round` 関数は、与えられた数値に最も近い整数を返します。

## 構文

```plain
round( decimal )
```

### 引数

- `decimal`
  - : 丸められる 10 進数の実数。

### 返値

`decimal` より小さいか、大きいか、等しい最も近い整数です。

## 解説

- -0.5 は負のゼロに丸められます。0.4 は正のゼロに丸められます。

## 仕様書

[XPath 1.0 4.4](https://www.w3.org/TR/xpath-10/#function-round)<sup>(英語)</sup>

## Gecko の対応

対応済み。

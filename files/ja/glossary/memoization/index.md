---
title: Memoization (メモ化)
slug: Glossary/Memoization
l10n:
  sourceCommit: 9f46f08d20b21498293cbf6b84f508103272ec6f
---

**メモ化** (Memoization) は、{{glossary("function", "関数")}} 呼び出しの結果を保存しておき、同じ入力でその関数が再度呼び出されたときに、保存しておいた結果を返す最適化手法です。これにより、計算を繰り返すことを避けられます。

以下は、メモ化の一般的なパターンです。

```js
const argToResult = new Map();

function memoizedFunction(arg) {
  if (argToResult.has(arg)) {
    return argToResult.get(arg);
  }
  const result = heavyComputation(arg);
  argToResult.set(arg, result);
  return result;
}
```

メモ化は、追加のメモリーと引き換えに、実行速度を向上させる可能性があります。同じ入力に対して同じ結果を返し、副作用のない関数に適しています。特に、同じ入力で何度も呼び出されることが想定される場合に有効です。たとえば、同じ引数での再帰呼び出しが多数発生する可能性があるため、{{Glossary("recursion", "再帰")}} においてよく用いられます。

## 関連情報

- [メモ化](https://ja.wikipedia.org/wiki/メモ化) - ウィキペディア
- [スマート / 自己書き換え / 遅延ゲッター](/ja/docs/Web/JavaScript/Reference/Functions/get#スマート_自己書き換え_遅延ゲッター)

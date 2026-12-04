---
title: Memoization (メモ化)
slug: Glossary/Memoization
l10n:
  sourceCommit: 9f46f08d20b21498293cbf6b84f508103272ec6f
---

**メモ化**は、{{glossary("function", "関数")}} 呼び出しの結果を保存し、同じ入力で再びその関数が呼び出されたときに、保存した結果を返す最適化手法です。これにより、計算を繰り返すことを避けられます。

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

メモ化は、メモリーを追加で使う代わりに、実行速度が向上する可能性があります。同じ入力に対して同じ結果を返し、副作用のない関数に適しています。特に、同じ入力で何度も呼び出されることが予想される場合に有効です。例えば、同じ引数での再帰呼び出しが多く発生する {{Glossary("recursion")}} では、よく使用されます。

## 関連情報

- [メモ化](https://ja.wikipedia.org/wiki/%E3%83%A1%E3%83%A2%E5%8C%96) - ウィキペディア
- [スマート / 自己上書き / 遅延ゲッター](/ja/docs/Web/JavaScript/Reference/Functions/get#smart_self-overwriting_lazy_getters)

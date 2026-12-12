---
title: "WorkerGlobalScope: setTimeout() メソッド"
short-title: setTimeout()
slug: Web/API/WorkerGlobalScope/setTimeout
l10n:
  sourceCommit: 9de14917b151f7db567a65d44c2685cea754b12a
---

{{APIRef("HTML DOM")}}{{AvailableInWorkers("worker")}}

> [!WARNING]
> `code` 引数が使用された場合、このメソッドはその値を JavaScript として動的に実行します。
> このような API は[インジェクションシンク](/ja/docs/Web/API/Trusted_Types_API#概念と使い方)と呼ばれ、[クロスサイトスクリプティング (XSS)](/ja/docs/Web/Security/Attacks/XSS) 攻撃の攻撃経路となる可能性があります。
>
> このリスクを軽減するには、文字列の代わりに常に {{domxref("TrustedScript")}} オブジェクトを代入し、[信頼型の強制](/ja/docs/Web/API/Trusted_Types_API#csp_を使用した信頼型の強制)を行ってください。
> 詳細については、`Window.setTimeout()` の[セキュリティ上の注意事項](/ja/docs/Web/API/Window/setTimeout#セキュリティ上の注意事項)を参照してください。

**`setTimeout()`** は {{domxref("WorkerGlobalScope")}} インターフェイスのメソッドで、時間切れになると、関数または指定されたコードの断片を実行するタイマーを設定します。

## 構文

```js-nolint
setTimeout(code)
setTimeout(code, delay)

setTimeout(func)
setTimeout(func, delay)
setTimeout(func, delay, param1)
setTimeout(func, delay, param1, param2)
setTimeout(func, delay, param1, param2, /* …, */ paramN)
```

### 引数

- `func`
  - : タイマーが満了した後に実行する関数 ({{jsxref("Function")}}) です。
- `code`
  - : {{domxref("TrustedScript")}} または、コンパイルされ、タイマーが満了したときに実行される任意のコードの文字列。
    これは関数を渡す代わりに使用できますが、{{jsxref("Global_Objects/eval", "eval()")}} の使用がセキュリティリスクとなるのと同じ理由から、推奨されません。
- `delay` {{optional_inline}}
  - : 指定した関数やコードを実行する前にタイマーが待つ時間をミリ秒単位で指定します。
    指定されなかった場合のデフォルト値は 0 です。

    注意:
    - 待ち時間の最大値は 2147483647 ms です。それより大きい値を指定すると、オーバーフローまたは 0 が使用される可能性があります。
      詳細については、[最大待ち時間](/ja/docs/Web/API/Window/setTimeout#最大待ち時間)を参照してください。
    - 実際の待ち時間は、設定した値より長くなることがあります。
      例えば、`delay` を 0 に設定した場合、「直ちに」ではなく次のイベントサイクルで実行されます。
      詳細については、[待ち時間が指定値より長い理由](/ja/docs/Web/API/Window/setTimeout#待ち時間が指定値より長い理由)を参照してください。
    - 値が数値でない場合、暗黙的な[型変換](/ja/docs/Glossary/Type_coercion)が行われ、数値に変換されます。
      予期しない驚くべき結果になることがあります。例については、[数値でない `delay` の値は暗黙的に数値に強制される](/ja/docs/Web/API/Window/setTimeout#delay_の値が数値でない場合は暗黙に数値に強制される)を参照してください。

- `param1`, …, `paramN` {{optional_inline}}
  - : タイマーが満了したときに、`func` で指定された関数に渡す追加の引数です。

### 返値

呼び出しによって作成されたタイマーを一意に識別する正の整数（通常は 1 から 2,147,483,647 の範囲内）です。
この識別子は、よく「タイムアウト ID」と呼ばれ、{{domxref("Window.clearTimeout","clearTimeout()")}} に渡すことで、タイマーを停止することができます。

同じグローバル環境（特定のウィンドウやワーカーなど）では、元のタイマーがアクティブである限り、タイムアウト ID が新しいタイマーに再利用されることはありません。
ただし、グローバル環境が異なると、それぞれ独立したタイマー ID のプールが管理されます。

### 例外

- {{jsxref("SyntaxError")}}
  - : `code` をスクリプトとして構文解析できない場合に発生します。
- {{jsxref("TypeError")}}
  - : [信頼型](/ja/docs/Web/API/Trusted_Types_API)が [CSP によって強制されている](/ja/docs/Web/API/Trusted_Types_API#csp_を使用した信頼型の強制)場合で、かつデフォルトのポリシーが定義されていないときに、`code` 引数が文字列に設定されていると、この例外が発生します。
    また、第一引数が対応している型（関数、文字列、`TrustedScript`）のいずれでもない場合にも、この例外が発生します。

## 解説

詳しい説明は {{domxref("Window.setTimeout()")}} を参照してください。

## 例

例については {{domxref("Window.setTimeout()")}} を参照してください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`setTimeout` のポリフィルで、コールバックに引数を渡すことができるもの (`core-js`)](https://core-js.io/docs/features/web-standards/settimeout-setinterval)
- {{domxref("Window.setTimeout()")}}
- {{domxref("WorkerGlobalScope.clearTimeout()")}}
- {{domxref("WorkerGlobalScope.setInterval()")}}
- {{domxref("DedicatedWorkerGlobalScope.requestAnimationFrame()")}}
- {{domxref("WorkerGlobalScope.queueMicrotask()")}}

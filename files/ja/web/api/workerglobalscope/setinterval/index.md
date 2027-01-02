---
title: "WorkerGlobalScope: setInterval() メソッド"
short-title: setInterval()
slug: Web/API/WorkerGlobalScope/setInterval
l10n:
  sourceCommit: 9de14917b151f7db567a65d44c2685cea754b12a
---

{{APIRef("HTML DOM")}} {{AvailableInWorkers("window_and_worker")}}

> [!WARNING]
> `code` 引数が使用された場合、このメソッドはその値を JavaScript として動的に実行します。
> このような API は[インジェクションシンク](/ja/docs/Web/API/Trusted_Types_API#概念と使い方)と呼ばれ、[クロスサイトスクリプティング (XSS)](/ja/docs/Web/Security/Attacks/XSS) 攻撃の攻撃経路となる可能性があります。
>
> このリスクを軽減するには、文字列の代わりに常に {{domxref("TrustedScript")}} オブジェクトを代入し、[信頼型の強制](/ja/docs/Web/API/Trusted_Types_API#csp_を使用した信頼型の強制)を行ってください。
> 詳細については、`Window.setInterval()` の[セキュリティ上の注意事項](/ja/docs/Web/API/Window/setInterval#セキュリティ上の注意事項)を参照してください。

**`setInterval()`** は {{domxref("WorkerGlobalScope")}} インターフェイスのメソッドで、一定の間隔を置いて関数やコードスニペットを繰り返し呼び出します。

アニメーションなど、繰り返し実行される関数の待ち時間を設定するために一般的に使用されます。
{{domxref("WorkerGlobalScope.clearInterval", "clearInterval()")}} を使用してインターバルをキャンセルできます。
詳細については、{{domxref("Window.setInterval()")}} を参照してください。

指定した待ち時間の後に関数を一度だけ呼び出す場合は、{{domxref("WorkerGlobalScope.setTimeout", "setTimeout()")}} を使用してください。

## 構文

```js-nolint
setInterval(code)
setInterval(code, delay)

setInterval(func)
setInterval(func, delay)
setInterval(func, delay, param1)
setInterval(func, delay, param1, param2)
setInterval(func, delay, param1, param3, /* …, */ paramN)
```

### 引数

- `func`
  - : `delay` ミリ秒が経過するたびに実行する関数 ({{jsxref("Function")}}) です。最初の実行は `delay` ミリ秒後に行われます。
- `code`
  - : {{domxref("TrustedScript")}} または、コンパイルされ、`delay` ミリ秒が経過するたびに実行される任意のコードの文字列。
    これは関数を渡す代わりに使用できますが、{{jsxref("Global_Objects/eval", "eval()")}} の使用がセキュリティリスクとなるのと同じ理由から、推奨されません。
- `delay` {{optional_inline}}
  - : 指定した関数またはコードを実行する間隔をミリ秒単位で指定します。指定されなかった場合のデフォルト値は 0 です。
    許容される `delay` 値の範囲についての詳細は、`Window.setInterval` の[待ち時間の制約](/ja/docs/Web/API/Window/setInterval#待ち時間の制約)をご覧ください。
- `param1`, …, `paramN` {{optional_inline}}
  - : タイマーが満了したときに、 _func_ で指定した関数に渡す追加の引数です。

### 返値

呼び出しによって作成されたインターバルタイマーを一意に識別する正の整数（通常は 1 から 2,147,483,647 の範囲内）です。

この識別子は、よく「インターバル ID」と呼ばれ、{{domxref("WorkerGlobalScope.clearInterval", "clearInterval()")}} に渡すことで、指定した関数の反復実行を停止することができます。

### 例外

- {{jsxref("SyntaxError")}}
  - : `code` をスクリプトとして構文解析できない場合に発生します。
- {{jsxref("TypeError")}}
  - : [信頼型](/ja/docs/Web/API/Trusted_Types_API)が [CSP によって強制されている](/ja/docs/Web/API/Trusted_Types_API#csp_を使用した信頼型の強制)場合で、かつデフォルトのポリシーが定義されていないときに、`code` 引数が文字列に設定されていると、この例外が発生します。
    また、第一引数が対応している型（関数、文字列、`TrustedScript`）のいずれでもない場合にも、この例外が発生します。

## 例

例については {{domxref("Window.setInterval", "setInterval()")}} を参照してください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`setInterval` のポリフィルで、コールバックに引数を渡すことができるもの (`core-js`)](https://core-js.io/docs/features/web-standards/settimeout-setinterval)
- {{domxref("Window.setInterval()")}}
- {{domxref("WorkerGlobalScope.clearInterval()")}}
- {{domxref("WorkerGlobalScope.setTimeout()")}}
- {{domxref("DedicatedWorkerGlobalScope.requestAnimationFrame()")}}

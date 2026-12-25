---
title: "SyntaxError: await is only valid in async functions, async generators and modules"
slug: Web/JavaScript/Reference/Errors/Bad_await
l10n:
  sourceCommit: 696a0436bb4dd20eb4d30ac3f1d4fc5140d1eee9
---

JavaScript の例外 "await is only valid in async functions, async generators and modules" は、{{jsxref("Operators/await", "await")}} 式が[非同期関数](/ja/docs/Web/JavaScript/Reference/Statements/async_function)、[モジュール](/ja/docs/Web/JavaScript/Guide/Modules)、またはそのほかの非同期コンテキスト以外で使用された場合に発生します。

## エラーメッセージ

```plain
SyntaxError: await is only valid in async functions and the top level bodies of modules (V8 ベース)
SyntaxError: await is only valid in async functions, async generators and modules (Firefox)
SyntaxError: Unexpected identifier (Safari)
```

## エラー型

{{jsxref("SyntaxError")}}.

## エラーの原因

JavaScript の実行はブロックされてはいけません。`await` はプログラムの実行をブロックしません。代わりに、周囲の非同期タスクの実行を一時停止し、ほかのタスクの実行を続けられるようにします。そのため、`await` は通常の関数、ジェネレーター関数、スクリプトの最上位など、同期的な処理には使用できません。現在のファイルがスクリプトなのかモジュールなのかは、常に明確とは限りません。詳細については、[モジュールガイド](/ja/docs/Web/JavaScript/Guide/Modules#最上位の_await)を参照してください。

## 例

### 最上位の await

スクリプトの最上位で `await` を使用することはできません。

```html example-bad
<script>
  await fetch("https://example.com");
  // SyntaxError: await is only valid in async functions, async generators and modules
</script>
```

代わりに、スクリプトをモジュールにします。

```html example-good
<script type="module">
  await fetch("https://example.com");
</script>
```

### 非同期コールバック

同期コールバック内で `await` を使用することはできません。

```js-nolint example-bad
urls.forEach((url) => {
  await fetch(url);
  // SyntaxError: await is only valid in async functions, async generators and modules
});
```

代わりに、コールバックを非同期にします。詳しくは[プロミスの使用ガイド](/ja/docs/Web/JavaScript/Guide/Using_promises#合成)を参照してください。

```js example-good
Promise.all(
  urls.map(async (url) => {
    await fetch(url);
  }),
);
```

## 関連情報

- {{jsxref("Operators/await", "await")}}

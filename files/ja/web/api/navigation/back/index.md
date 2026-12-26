---
title: "Navigation: back() メソッド"
short-title: back()
slug: Web/API/Navigation/back
l10n:
  sourceCommit: 7e14795a6ef2bf5e760c315ce64800dd1cd98c29
---

{{APIRef("Navigation API")}}

**`back()`** は {{domxref("Navigation")}} インターフェイスのメソッドで、ナビゲーション履歴を 1 項目後方に移動します。

## 構文

```js-nolint
back(options)
```

### 引数

- `options` {{optional_inline}}
  - : 以下のプロパティを含むオプションオブジェクトです。
    - `info` {{optional_inline}}
      - : 開発者が定義した情報で、{{domxref("Navigation/navigate_event", "navigate")}} イベントへ渡され、{{domxref("NavigateEvent.info")}} で利用できます。任意のデータ型を指定できます。例えば、移動方法（左へスワイプ、右へスワイプ、ホームへ移動）に応じて、新しく移動先に表示するコンテンツに異なるアニメーションを使用したい場合があります。使用するアニメーションを示す文字列を `info` として渡すことができます。

### 返値

以下のプロパティを持つオブジェクトです。

- `committed`
  - : 表示されている URL が変更され、新しい {{domxref("NavigationHistoryEntry")}} が作成されたときに履行される {{jsxref("Promise")}}。
- `finished`
  - : `intercept()` ハンドラーが返すすべてのプロミスが履行されたときに履行される {{jsxref("Promise")}}。{{domxref("Navigation/navigatesuccess_event", "navigatesuccess")}} イベントが発生したときに {{domxref("NavigationTransition.finished")}} プロミスが履行されることと同等です。

ナビゲーションが何らかの理由で失敗した場合、これらのプロミスのいずれかが拒否されます。

### 例外

- `InvalidStateError` {{domxref("DOMException")}}
  - : {{domxref("Navigation.currentEntry")}} の {{domxref("NavigationHistoryEntry.index")}} の値が -1 または 0 の場合に発生します。これは、現在の {{domxref("Document")}} がまだアクティブでない場合、現在の履歴項目が履歴の先頭で後方へ移動できない場合、または現在の {{domxref("Document")}} がアンロード中の場合です。

## 例

```js
async function backHandler() {
  if (navigation.canGoBack) {
    await navigation.back().finished;
    // ナビゲーションが完了した後の必要なクリーンアップを処理
  } else {
    displayBanner("最初のページにいます");
  }
}

async function forwardHandler() {
  if (navigation.canGoForward) {
    await navigation.forward().finished;
    // ナビゲーションが完了した後の必要なクリーンアップを処理
  } else {
    displayBanner("最後のページにいます");
  }
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Modern client-side routing: the Navigation API](https://developer.chrome.com/docs/web-platform/navigation-api/)<sup>(英語)</sup>
- [Navigation API explainer](https://github.com/WICG/navigation-api/blob/main/README.md)<sup>(英語)</sup>

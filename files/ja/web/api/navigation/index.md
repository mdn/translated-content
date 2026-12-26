---
title: Navigation
slug: Web/API/Navigation
l10n:
  sourceCommit: e7ffb2866dc8b67280801535c7f58bf073a5aaf9
---

{{APIRef("Navigation API")}}

**`Navigation`** は{{domxref("Navigation API", "ナビゲーション API", "", "nocode")}} のインターフェイスで、現在の `window` におけるすべてのナビゲーション操作を一元的に制御できます。プログラムによるナビゲーションの開始、ナビゲーション履歴の項目の確認、ナビゲーションの発生時の管理などが含まれます。

このインターフェイスには、{{domxref("Window.navigation")}} プロパティを介してアクセスします。

Navigation API が公開する履歴項目は、現在の閲覧コンテキスト内で作成され、現在のページと同じオリジンを持つものだけです（埋め込み {{htmlelement("iframe")}} 内のナビゲーションやオリジンをまたぐナビゲーションなどは除外されます）。これにより、アプリケーション専用の過去の履歴項目の正確なリストが提供されます。そのため、古い {{domxref("History API", "History API", "", "nocode")}} よりも、履歴内の移動が大幅に安全になります。

{{InheritanceDiagram}}

## インスタンスプロパティ

親である {{DOMxRef("EventTarget")}} からプロパティを継承します。

- {{domxref("Navigation.activation", "activation")}} {{ReadOnlyInline}}
  - : この文書を「アクティブ化」した直近の文書間ナビゲーションに関する情報を含む {{domxref("NavigationActivation")}} オブジェクトを返します。
- {{domxref("Navigation.canGoBack", "canGoBack")}} {{ReadOnlyInline}}
  - : ナビゲーション履歴を後方に移動できる場合は `true` を返します（すなわち、{{domxref("Navigation.currentEntry", "currentEntry")}} が履歴項目のリストの先頭ではない場合）。移動できない場合は `false` を返します。
- {{domxref("Navigation.canGoForward", "canGoForward")}} {{ReadOnlyInline}}
  - : ナビゲーション履歴を前方に移動できる場合は `true` を返します（すなわち、{{domxref("Navigation.currentEntry", "currentEntry")}} が履歴項目のリストの末尾ではない場合）。移動できない場合は `false` を返します。
- {{domxref("Navigation.currentEntry", "currentEntry")}} {{ReadOnlyInline}}
  - : 現在ユーザーがナビゲートしている位置を表す {{domxref("NavigationHistoryEntry")}} オブジェクトを返します。
- {{domxref("Navigation.transition", "transition")}} {{ReadOnlyInline}}
  - : 進行中のナビゲーションの状態を表す {{domxref("NavigationTransition")}} オブジェクトを返し、ナビゲーションの追跡に使用できます。現在進行中のナビゲーションがない場合は `null` を返します。

## インスタンスメソッド

親である {{DOMxRef("EventTarget")}} からメソッドを継承します。

- {{domxref("Navigation.back", "back()")}}
  - : ナビゲーション履歴を 1 項目後方に移動します。
- {{domxref("Navigation.entries", "entries()")}}
  - : 既存のすべての履歴項目を表す {{domxref("NavigationHistoryEntry")}} オブジェクトの配列を返します。
- {{domxref("Navigation.forward", "forward()")}}
  - : ナビゲーション履歴を 1 項目前方に移動します。
- {{domxref("Navigation.navigate", "navigate()")}}
  - : 指定された URL に移動し、履歴項目のリストに指定された状態を更新します。
- {{domxref("Navigation.reload", "reload()")}}
  - : 現在の URL を再読み込みし、履歴項目のリストに指定された状態を更新します。
- {{domxref("Navigation.traverseTo", "traverseTo()")}}
  - : {{domxref("NavigationHistoryEntry.key", "key")}} で識別される特定の {{domxref("NavigationHistoryEntry")}} に移動します。
- {{domxref("Navigation.updateCurrentEntry", "updateCurrentEntry()")}}
  - : {{domxref("Navigation.currentEntry","currentEntry")}} の状態を更新します。ナビゲーションや再読み込みとは独立して状態を変更する場合に使用します。

## イベント

親である {{DOMxRef("EventTarget")}} からイベントを継承します。

- {{domxref("Navigation/currententrychange_event", "currententrychange")}}
  - : {{domxref("Navigation.currentEntry")}} が変更されたときに発生します。
- {{domxref("Navigation/navigate_event", "navigate")}}
  - : [あらゆる種類のナビゲーション](https://github.com/WICG/navigation-api#appendix-types-of-navigations)<sup>(英語)</sup>が開始されたときに発生し、必要に応じて介入することができます。
- {{domxref("Navigation/navigateerror_event", "navigateerror")}}
  - : ナビゲーションが失敗したときに発生します。
- {{domxref("Navigation/navigatesuccess_event", "navigatesuccess")}}
  - : ナビゲーションが正常に完了したときに発生します。

## 例

### 履歴内の前後への移動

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

### 特定の履歴項目への移動

```js
// JavaScript の起動時に、最初に読み込まれたページのキーを取得
// ユーザーが常にそこへ戻れるようにする
const { key } = navigation.currentEntry;
backToHomeButton.onclick = () => navigation.traverseTo(key);

// 別のページへ移動しても、ボタンは常に動作する
await navigation.navigate("/another_url").finished;
```

### ナビゲーションと状態の更新

```js
navigation.navigate(url, { state: newState });
```

または

```js
navigation.reload({ state: newState });
```

また、状態がナビゲーションや再読み込みとは独立している場合は、次のようになります。

```js
navigation.updateCurrentEntry({ state: newState });
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Modern client-side routing: the Navigation API](https://developer.chrome.com/docs/web-platform/navigation-api/)<sup>(英語)</sup>
- [Navigation API explainer](https://github.com/WICG/navigation-api/blob/main/README.md)<sup>(英語)</sup>
- [Navigation API ライブデモ](https://mdn.github.io/dom-examples/navigation-api/)（[デモソースの確認](https://github.com/mdn/dom-examples/tree/main/navigation-api)<sup>(英語)</sup>）

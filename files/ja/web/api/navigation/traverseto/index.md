---
title: "Navigation: traverseTo() メソッド"
short-title: traverseTo()
slug: Web/API/Navigation/traverseTo
l10n:
  sourceCommit: 7e14795a6ef2bf5e760c315ce64800dd1cd98c29
---

{{APIRef("Navigation API")}}

**`traverseTo()`** は {{domxref("Navigation")}} インターフェイスのメソッドで、指定された {{domxref("NavigationHistoryEntry.key", "key")}} によって識別される {{domxref("NavigationHistoryEntry")}} に移動します。

## 構文

```js-nolint
traverseTo(key)
traverseTo(key, options)
```

### 引数

- `key`
  - : 移動先の {{domxref("NavigationHistoryEntry")}} の `key` です。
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
  - : {{domxref("Navigation.currentEntry")}} の {{domxref("NavigationHistoryEntry.index")}} の値が -1 の場合（現在の {{domxref("Document")}} がまだアクティブでないことを意味する）、ナビゲーション履歴リストに指定されたキーを持つ {{domxref("NavigationHistoryEntry")}} が含まれていない場合、または現在の {{domxref("Document")}} がアンロード中の場合に発生します。

## 例

### ホームボタンの設定

```js
function initHomeBtn() {
  // 最初に読み込まれた項目のキーを取得
  // ユーザーが常にこのビューに戻れるようにする
  const { key } = navigation.currentEntry;
  backToHomeButton.onclick = () => {
    navigation.traverseTo(key);
  };
}
// リンククリックなどの navigate イベントに介入し、
// 単一ページナビゲーションに置き換える
navigation.addEventListener("navigate", (event) => {
  event.intercept({
    async handler() {
      // 別のビューへ移動
      // 「ホーム」ボタンは常に動作する
    },
  });
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Modern client-side routing: the Navigation API](https://developer.chrome.com/docs/web-platform/navigation-api/)<sup>(英語)</sup>
- [Navigation API explainer](https://github.com/WICG/navigation-api/blob/main/README.md)<sup>(英語)</sup>

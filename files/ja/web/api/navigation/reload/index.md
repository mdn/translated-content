---
title: "Navigation: reload() メソッド"
short-title: reload()
slug: Web/API/Navigation/reload
l10n:
  sourceCommit: d761f12b87a1cc18e37ed9b889ee1aecdb64c255
---

{{APIRef("Navigation API")}}

**`reload()`** は {{domxref("Navigation")}} インターフェイスのメソッドで、現在の URL を再読み込みし、履歴項目リストに指定された状態を更新します。

なお、`reload()` は [`popstate` イベント](/ja/docs/Web/API/Window/popstate_event)を発生させません。このイベントは、履歴項目の「走査」を発生させるソフトナビゲーションでのみ発生します。

## 構文

```js-nolint
reload()
reload(options)
```

### 引数

- `options` {{optional_inline}}
  - : 以下のプロパティを含むオプションオブジェクトです。
    - `state` {{optional_inline}}
      - : ナビゲーション完了後に関連する {{domxref("NavigationHistoryEntry")}} に保存される開発者定義の情報です。{{domxref("NavigationHistoryEntry.getState", "getState()")}} を介して取得できます。
        任意のデータ型を指定できます。例えば、アクセス解析のためにページの訪問回数を保存したり、ユーザーが最後に操作した状態を復元できるよう UI の状態詳細を保存したりできます。
        `state` に保存するデータは[構造化複製可能](/ja/docs/Web/API/Web_Workers_API/Structured_clone_algorithm)でなければなりません。
    - `info` {{optional_inline}}
      - : 開発者が定義した情報で、{{domxref("Navigation/navigate_event", "navigate")}} イベントへ渡され、{{domxref("NavigateEvent.info")}} で利用できます。
        任意のデータ型を指定できます。例えば、移動方法（左へスワイプ、右へスワイプ、ホームへ移動）に応じて、新しく移動先に表示するコンテンツに異なるアニメーションを使用したい場合があります。
        使用するアニメーションを示す文字列を `info` として渡すことができます。

### 返値

以下のプロパティを持つオブジェクトです。

- `committed`
  - : 表示されている URL が変更され、新しい {{domxref("NavigationHistoryEntry")}} が作成されたときに履行される {{jsxref("Promise")}}。
- `finished`
  - : `intercept()` ハンドラーが返すすべてのプロミスが履行されたときに履行される {{jsxref("Promise")}}。{{domxref("Navigation/navigatesuccess_event", "navigatesuccess")}} イベントが発生したときに {{domxref("NavigationTransition.finished")}} プロミスが履行されることと同等です。

ナビゲーションが何らかの理由で失敗した場合、これらのプロミスのいずれかが拒否されます。

### 例外

- `DataCloneError` {{domxref("DOMException")}}
  - : `state` 引数に構造化複製可能ではない値が含まれていた場合に発生します。

## 例

### `info` と `state` の使用

```js
async function handleReload() {
  await navigation.reload({
    info: { animation: "fade-in" },
    state: { infoPaneOpen: true },
  }).finished;

  // アプリケーションの状態を更新
  // …
}
```

ページを再読み込みし、新しい状態項目を追加：

```js
async function handleReload() {
  await navigation.reload({
    state: { ...navigation.currentEntry.getState(), newState: 3 },
  }).finished;

  // アプリケーションの状態を更新
  // …
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Modern client-side routing: the Navigation API](https://developer.chrome.com/docs/web-platform/navigation-api/)<sup>(英語)</sup>
- [Navigation API explainer](https://github.com/WICG/navigation-api/blob/main/README.md)<sup>(英語)</sup>

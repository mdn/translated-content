---
title: "Navigation: navigate() メソッド"
short-title: navigate()
slug: Web/API/Navigation/navigate
l10n:
  sourceCommit: 7e14795a6ef2bf5e760c315ce64800dd1cd98c29
---

{{APIRef("Navigation API")}}

**`navigate()`** は {{domxref("Navigation")}} インターフェイスのメソッドで、指定された URL に移動し、履歴項目リストに指定された状態を更新します。

## 構文

```js-nolint
navigate(url)
navigate(url, options)
```

### 引数

- `url`
  - : 移動先の URL です。別ウィンドウの `navigation` オブジェクトで `navigate()` を呼び出す場合、URL は呼び出し元ウィンドウではなく、対象ウィンドウの URL を基準に解決されます。これは[履歴 API](/ja/docs/Web/API/History_API) の動作に一致しますが、[Location API](/ja/docs/Web/API/Location) の動作とは異なります。また、セキュリティ上の理由から `javascript:` URL は使用できません。
- `options` {{optional_inline}}
  - : 以下のプロパティを含むオプションオブジェクトです。
    - `state` {{optional_inline}}
      - : ナビゲーション完了後に関連する {{domxref("NavigationHistoryEntry")}} に保存される開発者定義の情報です。{{domxref("NavigationHistoryEntry.getState", "getState()")}} を介して取得できます。任意のデータ型を指定できます。例えば、アクセス解析のためにページの訪問回数を保存したり、ユーザーが最後に操作した状態を復元できるよう UI の状態詳細を保存したりできます。`state` に保存するデータは[構造化複製可能](/ja/docs/Web/API/Web_Workers_API/Structured_clone_algorithm)でなければなりません。
    - `info` {{optional_inline}}
      - : 開発者が定義した情報で、{{domxref("Navigation/navigate_event", "navigate")}} イベントへ渡され、{{domxref("NavigateEvent.info")}} で利用できます。任意のデータ型を指定できます。例えば、移動方法（左へスワイプ、右へスワイプ、ホームへ移動）に応じて、新しく移動先に表示するコンテンツに異なるアニメーションを使用したい場合があります。使用するアニメーションを示す文字列を `info` として渡すことができます。
    - `history` {{optional_inline}}
      - : このナビゲーションの履歴動作を設定する列挙値です。指定可能な値は次のとおりです。
        - `auto`: デフォルト値です。通常は `push` ナビゲーションを実行しますが、特殊な状況では `replace` ナビゲーションを実行します（下記の `NotSupportedError` の説明を参照）。
        - `push`: 新しい {{domxref("NavigationHistoryEntry")}} を項目リストに追加します。特殊な状況では失敗します（下記の `NotSupportedError` の説明を参照）。
        - `replace`: 現在の {{domxref("NavigationHistoryEntry")}} を置換します。

### 返値

以下のプロパティを持つオブジェクトです。

- `committed`
  - : 表示されている URL が変更され、新しい {{domxref("NavigationHistoryEntry")}} が作成されたときに履行される {{jsxref("Promise")}}。
- `finished`
  - : `intercept()` ハンドラーが返すすべてのプロミスが履行されたときに履行される {{jsxref("Promise")}}。{{domxref("Navigation/navigatesuccess_event", "navigatesuccess")}} イベントが発生したときに {{domxref("NavigationTransition.finished")}} プロミスが履行されることと同等です。

ナビゲーションが何らかの理由で失敗した場合、これらのプロミスのいずれかが拒否されます。

### 例外

- `DataCloneError` {{domxref("DOMException")}}
  - : `state` 引数に構造化複製可能ではない値が含まれている場合に発生します。
- `InvalidStateError` {{domxref("DOMException")}}
  - : 文書が現在アクティブでない場合に発生します。
- `SyntaxError` {{domxref("DOMException")}}
  - : `url` 引数が有効な URL でない場合に発生します。
- `NotSupportedError` {{domxref("DOMException")}}
  - : 次の場合に発生します。
    - `history` オプションが `push` に設定されており、ブラウザーが初期の `about:blank` 文書を表示している場合。
    - `url` のスキームが `javascript` の場合。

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

### 高機能な戻るボタン

ページが提供する「戻る」ボタンは、過去の履歴項目を確認することで、再読み込み後でも戻ることができます。

```js
backButtonEl.addEventListener("click", () => {
  if (
    navigation.entries()[navigation.currentEntry.index - 1]?.url ===
    "/product-listing"
  ) {
    navigation.back();
  } else {
    // ユーザーが URL を直接入力するなど、
    // 別の方法でここへ到達した場合
    navigation.navigate("/product-listing", { history: "replace" });
  }
});
```

### info と state の使用

```js
async function navigateHandler() {
  await navigation.navigate(url, {
    info: { animation: "swipe-right" },
    state: { infoPaneOpen: true },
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

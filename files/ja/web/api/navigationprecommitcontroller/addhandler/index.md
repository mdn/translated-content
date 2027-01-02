---
title: "NavigationPrecommitController: addHandler() メソッド"
short-title: addHandler()
slug: Web/API/NavigationPrecommitController/addHandler
l10n:
  sourceCommit: d1755079dbc4d1fb68c4bda0cf999fdf618e234a
---

{{APIRef("Navigation API")}}

**`addHandler()`** は {{domxref("NavigationPrecommitController")}} インターフェイスのメソッドで、事前コミットコード内でハンドラーコールバック関数を動的に追加でき、ナビゲーションがコミットされた後に実行されます。

ナビゲーションワークフローが、事前コミットコードの実行開始後まで判明しない情報に依存する場合に役立ちます。
事前コミットハンドラーと（コミット後の）ハンドラーが独立している場合は、{{domxref("NavigateEvent.intercept()")}} に渡す [`options.handler`](/ja/docs/Web/API/NavigateEvent/intercept#handler) 引数でハンドラーを指定できます。

## 構文

```js-nolint
addHandler(handler);
```

### 引数

- `handler`
  - : コミット後のナビゲーション処理動作を定義するコールバック関数です。プロミスを返します。

    このハンドラーコールバックは、`NavigateEvent.intercept()` メソッドに渡された場合と同様に呼び出され、{{domxref("Navigation.currentEntry", "currentEntry")}} プロパティが更新された後に実行されます。

### 返値

なし (`undefined`)。

### 例外

- `InvalidStateError` {{domxref("DOMException")}}
  - : 次の場合に発生します。
    - 元となる {{domxref("NavigateEvent")}} に介入されていない、またはキャンセルされた場合。
    - {{domxref("Document")}} が完全にアクティブでない場合。
- `SecurityError` {{domxref("DOMException")}}
  - : イベントの {{domxref("Event/isTrusted","isTrusted")}} 属性が `false` の場合に発生します。

## 例

その他の例については、{{domxref("NavigationPrecommitController")}} を参照してください。

### 基本的な使い方

次の例は、ページのデータを取得する `precommitHandler` の実装を示します。ページの種類に応じて異なるハンドラーを追加するために `addHandler()` を使用します（`fetchConfig`、`setupVideoPlayer()`、`setupArticleView()` の実装は示していません）。

```js
navigation.addEventListener("navigate", (event) => {
  event.intercept({
    async precommitHandler(controller) {
      const pageData = await fetchConfig();
      if (pageData.type === "video") {
        controller.addHandler(() => setupVideoPlayer());
      } else {
        controller.addHandler(() => setupArticleView());
      }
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

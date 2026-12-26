---
title: "NavigateEvent: navigationType プロパティ"
short-title: navigationType
slug: Web/API/NavigateEvent/navigationType
l10n:
  sourceCommit: 06ab986fc58ffb4e12b9f9962ee3c2783ce1290b
---

{{APIRef("Navigation API")}}

**`navigationType`** は {{domxref("NavigateEvent")}} インターフェイスの読み取り専用プロパティで、ナビゲーションの種類を返します。`push`、`reload`、`replace`、`traverse` のいずれかです。

## 値

ナビゲーションの種類を表す列挙値です。

指定可能な値は次のとおりです。

- `push`
  - : 新しい場所へ移動し、新しい項目を履歴リストの末尾に追加します。
- `reload`
  - : {{domxref("Navigation.currentEntry")}} を再読み込みします。
- `replace`
  - : {{domxref("Navigation.currentEntry")}} を新しい履歴項目で置換します。この新しい項目は同じ {{domxref("NavigationHistoryEntry.key", "key")}} を再利用しますが、異なる {{domxref("NavigationHistoryEntry.id", "id")}} が割り当てられます。
- `traverse`
  - : ブラウザーは既存の履歴項目から別の既存の履歴項目へ移動します。

## 例

### 戻る/進むを特別に処理する非同期トランジション

戻る/進むナビゲーションを特別に処理したい場合があります。例えば、キャッシュされたビューを画面に遷移させて再利用する場合です。これは次のように分岐することで実現できます。

```js
navigation.addEventListener("navigate", (event) => {
  // オリジンをまたぐナビゲーションなど、一部のナビゲーションには
  // 介入できません。ブラウザーが通常通り処理できるようにします。
  if (!event.canIntercept) {
    return;
  }

  // フラグメントナビゲーションやダウンロードには介入しません。
  if (event.hashChange || event.downloadRequest !== null) {
    return;
  }

  event.intercept({
    async handler() {
      if (myFramework.currentPage) {
        await myFramework.currentPage.transitionOut();
      }

      let { key } = event.destination;

      if (
        event.navigationType === "traverse" &&
        myFramework.previousPages.has(key)
      ) {
        await myFramework.previousPages.get(key).transitionIn();
      } else {
        // おそらく myFramework はレンダリングされたページを
        // myFramework.previousPages に保存します。
        await myFramework.renderPage(event.destination);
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
- [Navigation API explainer](https://github.com/WICG/navigation-api/blob/main/README.md)<sup>(英語)</sup>

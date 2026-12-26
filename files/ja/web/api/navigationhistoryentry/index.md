---
title: NavigationHistoryEntry
slug: Web/API/NavigationHistoryEntry
l10n:
  sourceCommit: 0563b7d83916b234fa637483211889e573df9440
---

{{APIRef("Navigation API")}}

**`NavigationHistoryEntry`** は{{domxref("Navigation API", "ナビゲーション API", "", "nocode")}} のインターフェイスで、単一のナビゲーション履歴項目を表します。

これらのオブジェクトには、一般に {{domxref("Navigation.currentEntry")}} プロパティと {{domxref("Navigation.entries()")}} メソッドを介してアクセスします。

ナビゲーション API が公開する履歴項目は、現在の閲覧コンテキスト内で作成され、現在のページと同じオリジンを持つものだけです（埋め込み {{htmlelement("iframe")}} 内のナビゲーションやオリジンをまたぐナビゲーションなどは除外されます）。これにより、アプリケーション専用の過去の履歴項目の正確なリストが提供されます。そのため、古い {{domxref("History API", "履歴 API", "", "nocode")}} よりも、履歴内の移動がはるかに安全になります。

{{InheritanceDiagram}}

## インスタンスプロパティ

親である {{DOMxRef("EventTarget")}} からプロパティを継承します。

- {{domxref("NavigationHistoryEntry.id", "id")}} {{ReadOnlyInline}}
  - : 履歴項目の `id` を返します。これは特定の履歴項目を常に表すユーザーエージェントが生成する一意の値で、ストレージキャッシュなどの外部リソースとの関連付けに役立ちます。
- {{domxref("NavigationHistoryEntry.index", "index")}} {{ReadOnlyInline}}
  - : 履歴項目の履歴項目リスト（すなわち、{{domxref("Navigation.entries()")}} が返すリスト）内でのインデックスを返します。項目がリストに存在しない場合は `-1` を返します。
- {{domxref("NavigationHistoryEntry.key", "key")}} {{ReadOnlyInline}}
  - : 履歴項目の `key` を返します。これは、項目自体ではなく項目リスト内での履歴項目のスロットを表すユーザーエージェントが生成する一意の値です。このスロットへの移動には {{domxref("Navigation.traverseTo()")}} を使用します。リスト内の項目が置換された場合（すなわち、{{domxref("NavigateEvent.navigationType")}} が `replace` の場合）は、同じ `key` が他の項目で再利用されます。
- {{domxref("NavigationHistoryEntry.sameDocument", "sameDocument")}} {{ReadOnlyInline}}
  - : この履歴項目が現在の {{domxref("Document")}} の値と同じ `document` の場合は `true`、それ以外の場合は `false` を返します。
- {{domxref("NavigationHistoryEntry.url", "url")}} {{ReadOnlyInline}}
  - : この履歴項目の絶対 URL を返します。項目が現在の文書とは異なる文書（`sameDocument` プロパティが `false`）に対応し、かつその文書が `no-referrer` または `origin` に設定された {{httpheader("Referrer-Policy")}} ヘッダーで取得された場合、このプロパティは `null` を返します。

## インスタンスメソッド

親である {{DOMxRef("EventTarget")}} からメソッドを継承します。

- {{domxref("NavigationHistoryEntry.getState", "getState()")}}
  - : この履歴項目に関連付けられている利用可能な状態の複製を返します。

## イベント

- {{domxref("NavigationHistoryEntry/dispose_event", "dispose")}}
  - : 項目が履歴項目リストに含まれなくなったときに発生します。

## 例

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
- [Navigation API ライブデモ](https://mdn.github.io/dom-examples/navigation-api/)（[デモソースの確認](https://github.com/mdn/dom-examples/tree/main/navigation-api)<sup>(英語)</sup>）

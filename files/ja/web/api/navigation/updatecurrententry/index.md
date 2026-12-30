---
title: "Navigation: updateCurrentEntry() メソッド"
short-title: updateCurrentEntry()
slug: Web/API/Navigation/updateCurrentEntry
l10n:
  sourceCommit: 7e14795a6ef2bf5e760c315ce64800dd1cd98c29
---

{{APIRef("Navigation API")}}

**`updateCurrentEntry()`** は {{domxref("Navigation")}} インターフェイスのメソッドで、{{domxref("Navigation.currentEntry","currentEntry")}} の `state` を更新します。ナビゲーションや再読み込みとは独立して状態を変更する場合に使用します。

## 構文

```js-nolint
updateCurrentEntry(options)
```

### 引数

- `options`
  - : 以下のプロパティを含むオプションオブジェクトです。
    - `state`
      - : ナビゲーション完了後に関連する {{domxref("NavigationHistoryEntry")}} に保存される開発者定義の情報です。{{domxref("NavigationHistoryEntry.getState", "getState()")}} を介して取得できます。任意のデータ型を指定できます。例えば、アクセス解析のためにページの訪問回数を保存したり、ユーザーが最後に操作した状態を復元できるよう UI の状態詳細を保存したりできます。`state` に保存するデータは[構造化複製可能](/ja/docs/Web/API/Web_Workers_API/Structured_clone_algorithm)でなければなりません。

### 返値

なし (`undefined`)。

### 例外

- `DataCloneError` {{domxref("DOMException")}}
  - : `state` 引数に構造化複製可能ではない値が含まれていた場合に発生します。
- `InvalidStateError` {{domxref("DOMException")}}
  - : {{domxref("Navigation.currentEntry")}} が `null` の場合、つまり現在の履歴項目が存在しない場合に発生します。例えば、現在のページが `about:blank` の場合に発生する可能性があります。

## 例

次のような方法で {{htmlelement("details")}} 要素の開閉状態を更新すると、ページの再読み込み時や別の場所から戻ったときに状態を復元できます。

```js
detailsElem.addEventListener("toggle", () => {
  navigation.updateCurrentEntry({ state: { detailOpen: detailsElem.open } });
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Modern client-side routing: the Navigation API](https://developer.chrome.com/docs/web-platform/navigation-api/)<sup>(英語)</sup>
- [Navigation API explainer](https://github.com/WICG/navigation-api/blob/main/README.md)<sup>(英語)</sup>

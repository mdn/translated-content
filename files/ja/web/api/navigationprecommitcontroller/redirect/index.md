---
title: "NavigationPrecommitController: redirect() メソッド"
short-title: redirect()
slug: Web/API/NavigationPrecommitController/redirect
l10n:
  sourceCommit: 81a384e18b61c1d1b23d7f58f1fbd8ec3af45558
---

{{APIRef("Navigation API")}}

**`redirect()`** は {{domxref("NavigationPrecommitController")}} インターフェイスのメソッドで、ブラウザーを指定された URL にリダイレクトし、履歴の動作と必要な状態情報を指定します。

## 構文

```js-nolint
redirect(url, options)
```

### 引数

- `url`
  - : リダイレクト先の URL です。
- `options` {{optional_inline}}
  - : プロパティに以下を含めることができるオプションオブジェクトです。
    - `state` {{optional_inline}}
      - : ナビゲーションとともに渡す状態情報を含みます。例えば、ログ記録やトラッキングの目的に使用できます。任意の値の型で表せます。ナビゲーションの状態は、結果として生成された履歴項目の {{domxref("NavigationHistoryEntry.getState()")}} メソッドを介して後から取得できます。
    - `history` {{optional_inline}}
      - : このリダイレクトをナビゲーション履歴にどのように追加するかを指定する列挙値です。次のいずれかの値を指定できます。
        - `auto`
          - : ブラウザーに処理を任せるデフォルト値です。
            - 元のナビゲーションが {{domxref("Navigation.navigate()")}} 呼び出しの結果として発生した場合、`navigate()` 呼び出しの [`history`](/ja/docs/Web/API/Navigation/navigate#history) オプションで指定された値になります。
            - それ以外の場合、通常は `push` が使用されますが、リダイレクト先がナビゲーション前の URL と同じ場合は `replace` になります。
        - `push`
          - : ナビゲーション履歴に新しい {{domxref("NavigationHistoryEntry")}} を追加し、利用可能な前方ナビゲーションを消去します（つまり、ユーザーが以前に別の場所へ移動し、リダイレクトを発生させるナビゲーションを開始する前に戻るボタンを使用して履歴を戻った場合）。
        - `replace`
          - : {{domxref("Navigation.currentEntry")}} を、結果として生成された新しい `NavigationHistoryEntry` に置換します。

> [!NOTE]
> `redirect()` メソッドは履歴の動作を `auto`、`push`、`replace` の間で変換できますが、`traverse` ナビゲーションを `push`/`replace` ナビゲーションに変換することはできません。また、その逆もできません。

### 返値

なし (`undefined`)。

### 例外

- `InvalidStateError` {{domxref("DOMException")}}
  - : 次の場合に発生します。
    - 元となる {{domxref("NavigateEvent")}} に介入されていない場合。
    - {{domxref("NavigateEvent.navigationType")}} が `push` または `replace` でない場合。
- `SyntaxError` {{domxref("DOMException")}}
  - : 指定された `url` が無効な場合に発生します。
- `SecurityError` {{domxref("DOMException")}}
  - : 現在の文書の URL を指定されたリダイレクト先の `url` に書き換えられない場合に発生します。

## 例

例については、メインの {{domxref("NavigationPrecommitController")}} ページを参照してください。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Modern client-side routing: the Navigation API](https://developer.chrome.com/docs/web-platform/navigation-api/)<sup>(英語)</sup>

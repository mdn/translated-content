---
title: "NavigateEvent: NavigateEvent() コンストラクター"
short-title: NavigateEvent()
slug: Web/API/NavigateEvent/NavigateEvent
l10n:
  sourceCommit: 77ea71add6054857698eb7ac1bfec8c7afe9ad4f
---

{{APIRef("Navigation API")}}

**`NavigateEvent()`** コンストラクターは、新しい {{domxref("NavigateEvent")}} オブジェクトのインスタンスを作成します。

## 構文

```js-nolint
new NavigateEvent(type, init)
```

### 引数

- `type`
  - : イベントの種類を表す文字列です。
- `init`
  - : {{domxref("Event/Event", "Event()")}} で定義されたプロパティに加えて、以下のプロパティを持つオブジェクトです。
    - `canIntercept` {{optional_inline}}
      - : ナビゲーションに介入できるかどうかを定義する論理値です（例えば、オリジンをまたぐナビゲーションには介入できません）。デフォルトは `false` です。
    - `destination`
      - : 移動先を表す {{domxref("NavigationDestination")}} オブジェクトです。
    - `downloadRequest` {{optional_inline}}
      - : ダウンロードナビゲーションの場合（例えば、`download` 属性を持つ {{htmlelement("a")}} 要素または {{htmlelement("area")}} 要素）、ダウンロードが要求されたファイルのファイル名です。デフォルトは `null` です。
    - `formData` {{optional_inline}}
      - : `POST` フォーム送信の場合、送信されたデータを表す {{domxref("FormData")}} オブジェクトです。デフォルトは `null` です。
    - `hashChange` {{optional_inline}}
      - : ナビゲーションがフラグメントナビゲーション（すなわち、同じ文書内のフラグメント識別子への移動）かどうかを定義する論理値です。デフォルトは `false` です。
    - `hasUAVisualTransition` {{optional_inline}}
      - : ユーザーエージェントがこのイベントを配信する前に、このナビゲーションに対して視覚的な遷移を実行したかどうかを定義する論理値です。デフォルトは `false` です。
    - `info` {{optional_inline}}
      - : ナビゲーションを開始した操作（例えば、{{domxref("Navigation.back()")}} または {{domxref("Navigation.navigate()")}}）によって渡された `info` データ値です。
    - `navigationType` {{optional_inline}}
      - : ナビゲーションの種類です。指定可能な値は `push`、`reload`、`replace`、`traverse` です。デフォルトは `push` です。
    - `signal`
      - : {{domxref("AbortSignal")}} です。ナビゲーションがキャンセルされた場合（例えば、ユーザーがブラウザーの「停止」ボタンを押した場合、または別のナビゲーションが開始されたことにより進行中のナビゲーションがキャンセルされた場合）、このシグナルは中止状態になります。
    - `sourceElement` {{optional_inline}}
      - : 要素によってナビゲーションが開始された場合、ナビゲーションを開始した要素を表す {{domxref("Element")}} オブジェクトです。要素によってナビゲーションが開始されなかった場合は `null` です。デフォルトは `null` です。
    - `userInitiated` {{optional_inline}}
      - : ユーザーによってナビゲーションが開始されたかどうかを定義する論理値です（例えば、リンクをクリック、フォームを送信、ブラウザーの「戻る」/「進む」ボタンを押した場合）。デフォルトは `false` です。

### 返値

新しい {{domxref("NavigateEvent")}} オブジェクトです。

## 例

開発者がこのコンストラクターを手動で使用することはありません。{{domxref("Navigation.navigate_event", "navigate")}} イベントが発生した結果としてハンドラーが呼び出されたとき、新しい `NavigateEvent` オブジェクトが構築されます。

```js
navigation.addEventListener("navigate", (event) => {
  // オリジンをまたぐナビゲーションやダウンロードリクエストなど、
  // このナビゲーションに介入すべきでない場合は早期に終了
  if (shouldNotIntercept(event)) {
    return;
  }

  const url = new URL(event.destination.url);

  if (url.pathname.startsWith("/articles/")) {
    event.intercept({
      async handler() {
        // URL はすでに変更されているため、新しいコンテンツを取得する間、
        // スピナーや読み込みページなどのプレースホルダーを表示
        renderArticlePagePlaceholder();

        // 新しいコンテンツを取得し、準備できたら表示
        const articleContent = await getArticleContent(url.pathname);
        renderArticlePage(articleContent);
      },
    });
  }
});
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Modern client-side routing: the Navigation API](https://developer.chrome.com/docs/web-platform/navigation-api/)<sup>(英語)</sup>
- [Navigation API explainer](https://github.com/WICG/navigation-api/blob/main/README.md)<sup>(英語)</sup>

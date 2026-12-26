---
title: NavigateEvent
slug: Web/API/NavigateEvent
l10n:
  sourceCommit: 77ea71add6054857698eb7ac1bfec8c7afe9ad4f
---

{{APIRef("Navigation API")}}

**`NavigateEvent`** は{{domxref("Navigation API", "ナビゲーション API", "", "nocode")}} のインターフェイスで、{{domxref("Navigation/navigate_event", "navigate")}} イベントのイベントオブジェクトです。このイベントは、[あらゆる種類のナビゲーション](https://github.com/WICG/navigation-api#appendix-types-of-navigations)<sup>(英語)</sup>が開始されたときに発生します（{{domxref("History API", "履歴 API", "", "nocode")}} の {{domxref("History.go()")}} のような機能の使用も含む）。`NavigateEvent` は、そのナビゲーションに関する情報へのアクセスを提供し、開発者がナビゲーションの処理に介入し制御することを可能にします。

{{InheritanceDiagram}}

## コンストラクター

- {{domxref("NavigateEvent.NavigateEvent", "NavigateEvent()")}}
  - : 新しい `NavigateEvent` オブジェクトのインスタンスを作成します。

## インスタンスプロパティ

親である {{DOMxRef("Event")}} からプロパティを継承します。

- {{domxref("NavigateEvent.canIntercept", "canIntercept")}} {{ReadOnlyInline}}
  - : ナビゲーションに介入できる場合は `true`、それ以外の場合は `false` を返します（例えば、オリジンをまたぐナビゲーションには介入できません）。
- {{domxref("NavigateEvent.destination", "destination")}} {{ReadOnlyInline}}
  - : 移動先を表す {{domxref("NavigationDestination")}} オブジェクトを返します。
- {{domxref("NavigateEvent.downloadRequest", "downloadRequest")}} {{ReadOnlyInline}}
  - : ダウンロードナビゲーションの場合（例えば、`download` 属性を持つ {{htmlelement("a")}} 要素または {{htmlelement("area")}} 要素）、ダウンロードが要求されたファイルのファイル名を返します。それ以外の場合は `null` を返します。
- {{domxref("NavigateEvent.formData", "formData")}} {{ReadOnlyInline}}
  - : `POST` フォーム送信の場合、送信されたデータを表す {{domxref("FormData")}} オブジェクトを返します。それ以外の場合は `null` を返します。
- {{domxref("NavigateEvent.hashChange", "hashChange")}} {{ReadOnlyInline}}
  - : ナビゲーションがフラグメントナビゲーション（すなわち、同じ文書内のフラグメント識別子への移動）の場合は `true`、それ以外の場合は `false` を返します。
- {{domxref("NavigateEvent.hasUAVisualTransition", "hasUAVisualTransition")}} {{ReadOnlyInline}}
  - : ユーザーエージェントがこのイベントを配信する前に、このナビゲーションに対して視覚的な遷移を実行した場合は `true`、それ以外の場合は `false` を返します。
- {{domxref("NavigateEvent.info", "info")}} {{ReadOnlyInline}}
  - : ナビゲーションを開始した操作（例えば、{{domxref("Navigation.back()")}} または {{domxref("Navigation.navigate()")}}）によって渡された `info` データ値を返します。`info` データが渡されなかった場合は `undefined` を返します。
- {{domxref("NavigateEvent.navigationType", "navigationType")}} {{ReadOnlyInline}}
  - : ナビゲーションの種類を返します。`push`、`reload`、`replace`、`traverse` のいずれかです。
- {{domxref("NavigateEvent.signal", "signal")}} {{ReadOnlyInline}}
  - : {{domxref("AbortSignal")}} を返します。ナビゲーションがキャンセルされた場合（例えば、ユーザーがブラウザーの「停止」ボタンを押した場合、または別のナビゲーションが開始されたことにより進行中のナビゲーションがキャンセルされた場合）、このシグナルは中止状態になります。
- {{domxref("NavigateEvent.sourceElement", "sourceElement")}} {{ReadOnlyInline}}
  - : 要素によってナビゲーションが開始された場合（例えばリンクをクリックした場合）、ナビゲーションを開始した要素を表す {{domxref("Element")}} オブジェクトを返します。
- {{domxref("NavigateEvent.userInitiated", "userInitiated")}} {{ReadOnlyInline}}
  - : ユーザーによってナビゲーションが開始された場合（例えば、リンクをクリック、フォームを送信、ブラウザーの「戻る」/「進む」ボタンを押した場合）は `true`、それ以外の場合は `false` を返します。

## インスタンスメソッド

親である {{DOMxRef("Event")}} からメソッドを継承します。

- {{domxref("NavigateEvent.intercept", "intercept()")}}
  - : このナビゲーションに介入し、{{domxref("NavigationDestination.url", "destination")}} URL への同一文書ナビゲーションにします。ナビゲーションの処理動作を定義するハンドラー関数に加え、ブラウザーのデフォルトのフォーカスおよびスクロール動作を必要に応じて有効または無効にする `focusReset` オプションと `scroll` オプションを指定できます。
- {{domxref("NavigateEvent.scroll", "scroll()")}}
  - : ナビゲーション処理が完了する前にブラウザーによるスクロール動作を発生させたい場合に呼び出すことで、ナビゲーションに応じて発生するブラウザーによるスクロール動作を手動で開始できます。

## 例

### `intercept()` を使用したナビゲーションの処理

```js
navigation.addEventListener("navigate", (event) => {
  // オリジンをまたぐナビゲーションやダウンロードリクエストなど、
  // このナビゲーションに介入すべきでない場合は早期に終了
  if (shouldNotIntercept(event)) return;

  const url = new URL(event.destination.url);

  if (url.pathname.startsWith("/articles/")) {
    event.intercept({
      async handler() {
        // URL はすでに変更されているため、
        // 新しいコンテンツを取得する間、スピナーや読み込みページなどのプレースホルダーを表示
        renderArticlePagePlaceholder();

        // 新しいコンテンツを取得し、準備できたら表示
        const articleContent = await getArticleContent(url.pathname);
        renderArticlePage(articleContent);
      },
    });
  }
});
```

> [!NOTE]
> Navigation API が利用できるようになる前は、同様の処理を行うには、リンク上のすべてのクリックイベントを待ち受け、`e.preventDefault()` を実行し、適切な {{domxref("History.pushState()")}} 呼び出しを行った上で、新しい URL に基づいてページビューを設定する必要がありました。また、ユーザーが開始したリンククリックのみを処理でき、すべてのナビゲーションには対応できませんでした。

### `scroll()` を使用したスクロールの処理

このナビゲーションへの介入の例では、`handler()` 関数は記事コンテンツを取得してレンダリングすることから始めますが、その後に二次的なコンテンツを取得してレンダリングします。二次的なコンテンツもレンダリングされるまで待つより、メインの記事コンテンツが利用可能になり次第、その位置にページをスクロールしてユーザーが操作できるようにする方が適切です。そのために、両者の間に {{domxref("NavigateEvent.scroll", "scroll()")}} 呼び出しを追加しています。

```js
navigation.addEventListener("navigate", (event) => {
  if (shouldNotIntercept(event)) return;
  const url = new URL(event.destination.url);

  if (url.pathname.startsWith("/articles/")) {
    event.intercept({
      async handler() {
        const articleContent = await getArticleContent(url.pathname);
        renderArticlePage(articleContent);

        event.scroll();

        const secondaryContent = await getSecondaryContent(url.pathname);
        addSecondaryContent(secondaryContent);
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
- [Navigation API ライブデモ](https://mdn.github.io/dom-examples/navigation-api/)（[デモソースの確認](https://github.com/mdn/dom-examples/tree/main/navigation-api)<sup>(英語)</sup>）

---
title: "NavigateEvent: intercept() メソッド"
short-title: intercept()
slug: Web/API/NavigateEvent/intercept
l10n:
  sourceCommit: 77ea71add6054857698eb7ac1bfec8c7afe9ad4f
---

{{APIRef("Navigation API")}}

**`intercept()`** は {{domxref("NavigateEvent")}} インターフェイスのメソッドで、このナビゲーションに介入し、{{domxref("NavigationDestination.url", "移動先")}} URL への同一文書ナビゲーションに変換します。

## 構文

```js-nolint
intercept()
intercept(options)
```

### 引数

- `options` {{optional_inline}}
  - : 以下のプロパティを含むオプションオブジェクトです。
    - `handler` {{optional_inline}}
      - : ナビゲーションの処理動作を定義するコールバック関数です。プロミスを返します。この関数は、{{domxref("Navigation.currentEntry", "currentEntry")}} プロパティが更新された後に実行されます。
    - `precommitHandler` {{optional_inline}}
      - : ナビゲーションがコミットされる直前に発生する動作を定義するコールバック関数です。引数として {{domxref("NavigationPrecommitController")}} オブジェクトを受け取り、プロミスを返します。この関数は、{{domxref("Navigation.currentEntry", "currentEntry")}} プロパティが更新される前に実行されます。
    - `focusReset` {{optional_inline}}
      - : ナビゲーションのフォーカス動作を定義します。次のいずれかの値を指定できます。
        - `after-transition`
          - : ハンドラー関数が返すプロミスが履行されると、ブラウザーは [`autofocus`](/ja/docs/Web/HTML/Reference/Global_attributes/autofocus) 属性を持つ最初の要素、または `autofocus` が設定された要素がない場合は {{htmlelement("body")}} 要素にフォーカスします。これがデフォルト値です。
        - `manual`
          - : デフォルトの動作を無効にします。
    - `scroll` {{optional_inline}}
      - : ナビゲーションのスクロール動作を定義します。次のいずれかの値を指定できます。
        - `after-transition`
          - : ブラウザーにスクロール処理を任せます。例えば、URL にフラグメントが含まれる場合は関連するフラグメント識別子へスクロールし、ページが再読み込みされた場合や履歴内のページが再訪問された場合は前回と同じ位置にスクロール位置を復元します。これがデフォルト値です。
        - `manual`
          - : デフォルトの動作を無効にします。

### 返値

なし (`undefined`)。

### 例外

- `InvalidStateError` {{domxref("DOMException")}}
  - : 現在の {{domxref("Document")}} がまだアクティブでない場合、またはナビゲーションがキャンセルされた場合に発生します。
- `SecurityError` {{domxref("DOMException")}}
  - : 次の場合に発生します。
    - ユーザーエージェントではなく、{{domxref("EventTarget.dispatchEvent", "dispatchEvent()")}} 呼び出しによってイベントが配信された場合。
    - ナビゲーションに介入できない場合（{{domxref("NavigateEvent.canIntercept")}} が `false`）。
    - キャンセル不可能なイベント（{{domxref("Event.cancelable")}} が `false`）で `precommitHandler()` コールバックが指定された場合。

## 解説

`intercept()` メソッドは、ナビゲーションが発生したときに同一文書 (SPA) ナビゲーションの動作を実装するために使用されます。例えば、リンクがクリックされたとき、フォームが送信されたとき、またはプログラムによるナビゲーションが開始されたとき（{{domxref("History.pushState()")}}、{{domxref("Window.location")}}など）です。

これは、`handler()` と `precommitHandler()` の 2 種類のコールバックを介して実行します。

### `handler()` による即時ナビゲーションの処理

`handler()` コールバックは、コミットされたナビゲーションに応答して実行されます。{{domxref("Navigation.currentEntry", "currentEntry")}} プロパティが更新された後、つまりブラウザー UI に新しい URL が表示され、履歴が新しい項目で更新された後に実行されます。

典型的な例は次のとおりです。特定のナビゲーションに応答して、特定のコンテンツをレンダリングして読み込むことができます。

```js
navigation.addEventListener("navigate", (event) => {
  const url = new URL(event.destination.url);

  if (url.pathname.startsWith("/articles/")) {
    event.intercept({
      async handler() {
        // 新しいコンテンツを取得し、準備できたら表示
        const articleContent = await getArticleContent(url.pathname);
        renderArticlePage(articleContent);
      },
    });
  }

  // 必要に応じて、ここにページ種別ごとの複数の条件を記載
});
```

`handler()` は、ナビゲーションがコミットされることを前提とするナビゲーション動作を実装するために使用してください。ユーザーには新しい内容を表示する必要があります。

### `precommitHandler()` による事前コミット処理

進行中のナビゲーションを変更またはキャンセルしたり、ナビゲーションが進行中でコミット前の間に処理を実行したりしたい場合があります。このようなシナリオは、`precommitHandler()` コールバックで処理できます。このコールバックは、{{domxref("Navigation.currentEntry", "currentEntry")}} プロパティが更新され、ブラウザー UI に新しい場所が表示される前に実行されます。

例えば、ユーザーが制限されたページへ移動し、サインインしていない場合、ブラウザーをサインインページへリダイレクトしたいことがあります。これは次のように処理できます。

```js
navigation.addEventListener("navigate", (event) => {
  const url = new URL(event.destination.url);

  if (url.pathname.startsWith("/restricted/") && !userSignedIn) {
    event.intercept({
      async precommitHandler(controller) {
        controller.redirect("/signin/", {
          state: "signin-redirect",
          history: "push",
        });
      },
    });
  }
});
```

このパターンは、元のナビゲーションをキャンセルしてリダイレクト先への新しいナビゲーションを開始する方法よりも簡単です。中間状態が公開されないためです。例えば、{{domxref("Navigation.navigatesuccess_event", "navigatesuccess")}} イベントまたは {{domxref("Navigation.navigateerror_event", "navigateerror")}} イベントが 1 回だけ発生します。また、ナビゲーションが {{domxref("Navigation.navigate()")}} の呼び出しによって開始された場合、リダイレクト先に到達したときにのみプロミスが履行されます。

`precommitHandler()` コールバックは、引数として {{domxref("NavigationPrecommitController")}} オブジェクトを受け取ります。このオブジェクトには {{domxref("NavigationPrecommitController.redirect", "redirect()")}} メソッドが含まれます。`redirect()` メソッドは、リダイレクト先の URL を表す文字列と、状態および履歴の動作を指定できるオプションオブジェクトという 2 つの引数を受け取ります。

`precommitHandler()` は一般に、移動先の URL がブラウザーに実際に表示される前に必要なナビゲーション動作の変更を処理し、必要に応じてナビゲーションをキャンセルまたは別の場所へリダイレクトします。

> [!NOTE]
> `precommitHandler()` はナビゲーションをキャンセルするために使用できるため、イベントの {{domxref("Event.cancelable")}} プロパティが `true` の場合にのみ期待どおりに動作します。キャンセル不可能なイベントで `precommitHandler()` を指定して `intercept()` を呼び出すと、`SecurityError` が発生します。

### `precommitHandler()` 内でコミット後処理をスケジューリング

前述のとおり、ナビゲーションのコミット後に処理を実行するため、`intercept()` メソッドに渡すオブジェクト内で `handler()` コールバックを指定できます。
この方法は、コミット後に必要な処理が事前コミットフェーズで実行される処理に依存しない場合に適しています。
依存する場合は、`precommitHandler()` 内で {{domxref("NavigationPrecommitController.addHandler()")}} を使用して、ナビゲーションのコミット後に実行されるハンドラーを動的に追加できます。

例えば、サインインしていないユーザーをサインインページへリダイレクトする前の例を拡張する次のコードを考えます。
このコードでは `addHandler()` を使用して、リダイレクトの理由を説明するメッセージを表示するコミット後ハンドラーコールバックを追加します。
このハンドラーは、サインインページへのリダイレクトという特定のケースでのみ実行されることに注意してください。

```js
navigation.addEventListener("navigate", (event) => {
  const url = new URL(event.destination.url);

  if (url.pathname.startsWith("/restricted/") && !userSignedIn) {
    event.intercept({
      async precommitHandler(controller) {
        controller.redirect("/signin/", {
          state: "signin-redirect",
          history: "push",
        });

        // /signin/ ページがコミットされたら addHandler を使用して処理を開始
        controller.addHandler(() => {
          showMessage("そのコンテンツを表示するにはサインインしてください。");
        });
      },
    });
  }
});
```

### ナビゲーションの成功または失敗への対応

`intercept()` ハンドラー関数が返すプロミスが履行されると、`Navigation` オブジェクトの {{domxref("Navigation/navigatesuccess_event", "navigatesuccess")}} イベントが発生し、ナビゲーションが正常に完了した後にクリーンアップコードを実行できるようになります。プロミスが拒否された場合、つまりナビゲーションが失敗した場合は、代わりに {{domxref("Navigation/navigateerror_event", "navigateerror")}} が発生し、失敗時の処理を適切に行えます。

ナビゲーションメソッド（{{domxref("Navigation.navigate()")}}など）の返値には `finished` プロパティもあります。これは前述のイベントが発生すると同時に履行または拒否されるため、成功または失敗のケースを処理する別の経路を提供します。

### `precommitHandler()` と `handler()` の相互作用

`precommitHandler()` コールバックと `handler()` コールバックは、同じ `intercept()` 呼び出し内に含めることができます。この場合、処理の順序は次のとおりです。

1. 最初に `precommitHandler()` ハンドラーが実行されます。
   - `precommitHandler()` のプロミスが履行されると、ナビゲーションがコミットされます。
   - `precommitHandler()` が拒否されると、`navigateerror` イベントが発生し、`committed` プロミスと `finished` プロミスが拒否され、ナビゲーションがキャンセルされます。

2. ナビゲーションがコミットされると、そのナビゲーション用に新しい {{domxref("NavigationHistoryEntry")}} が作成され、その `committed` プロミスが履行されます。

3. 次に `handler()` プロミスが実行されます。
   - `handler()` プロミスが履行され、`navigatesuccess` イベントが発生すると、ナビゲーションが完了したことを示すためにナビゲーションの `finished` プロミスも履行されます。
   - `handler()` が拒否されると、`navigateerror` イベントが発生し、`finished` プロミスが拒否され、ナビゲーションがキャンセルされます。

同じ `NavigateEvent` に対して複数の `intercept()` 呼び出しが行われた場合や、`precommitHandler()` 内で追加された `handler()` コールバックについても、上記の処理が維持されます。
すべての `precommitHandler()` コールバックが最初に呼び出され、すべてが解決するとナビゲーションがコミットされ、すべての `handler()` コールバックが呼び出されます。

### フォーカス動作の制御

デフォルトでは、`intercept()` を使用して処理されたナビゲーションが発生した後、文書のフォーカスは [`autofocus`](/ja/docs/Web/HTML/Reference/Global_attributes/autofocus) 属性が設定された DOM 内の最初の要素、または `autofocus` 属性が設定されていない場合は {{htmlelement("body")}} 要素にリセットされます。この動作を上書きして、ナビゲーション時にアクセシブルなフォーカス位置（例えば、新しい最上位見出し）を手動で実装するには、`focusReset` オプションを `manual` に設定します。

```js
navigation.addEventListener("navigate", (event) => {
  const url = new URL(event.destination.url);

  if (url.pathname.startsWith("/articles/")) {
    event.intercept({
      focusReset: manual,
      async handler() {
        // 新しいコンテンツを取得し、準備できたら表示
        const articleContent = await getArticleContent(url.pathname);
        renderArticlePage(articleContent);
        // カスタム関数でページフォーカスを処理
        setPageFocus();
      },
    });
  }
});
```

### スクロール動作の制御

`intercept()` によるナビゲーションが完了した後、次のスクロール動作が発生します。

- `push` ナビゲーションと `replace` ナビゲーション（{{domxref("Navigation.navigate()")}}を参照）では、ブラウザーは `event.destination.url` に指定されたフラグメントへスクロールを試みます。利用可能なフラグメントがない場合は、スクロール位置をページの先頭にリセットします。
- {{domxref("Navigation.traverseTo", "traverse")}} ナビゲーションと {{domxref("Navigation.reload", "reload")}} ナビゲーションでは、動作は `push` ナビゲーションと `replace` ナビゲーションと似ていますが、ブラウザーは `intercept()` のプロミスが履行されるまでスクロール復元処理を遅延します。プロミスが拒否された場合はスクロール復元を実行しません。遷移中にユーザーがスクロールした場合もスクロール復元は実行されません。

この動作を無効にするには、`scroll` オプションを `manual` に設定します。

```js
navigation.addEventListener("navigate", (event) => {
  const url = new URL(event.destination.url);

  if (url.pathname.startsWith("/articles/")) {
    event.intercept({
      scroll: manual,
      async handler() {
        // 新しいコンテンツを取得し、準備できたら表示
        const articleContent = await getArticleContent(url.pathname);
        renderArticlePage(articleContent);
        // カスタム関数でスクロール動作を処理
        setScroll();
      },
    });
  }
});
```

前述のデフォルトスクロール動作を手動で開始するには（ナビゲーションが完全に完了する前に、スクロール位置をページの先頭に早めにリセットしたい場合など）、{{domxref("NavigateEvent.scroll()")}} を呼び出します。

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

### `focusReset` と `scroll` の使用

{{domxref("NavigateEvent.formData")}} プロパティを確認することで、フォーム送信を検出できます。次の例では、すべてのフォーム送信を現在のページに留まるフォーム送信へ変換します。この場合、DOM を更新しないため、`focusReset` と `scroll` を使用してデフォルトのリセットおよびスクロール動作をキャンセルできます。

```js
navigation.addEventListener("navigate", (event) => {
  if (event.formData && event.canIntercept) {
    // ユーザーが同一ドメイン URL へ POST フォームを送信
    // (canIntercept が false の場合、イベントは情報提供のみです。
    // このリクエストには介入できませんが、完全に停止するために
    // .preventDefault() を呼び出せる場合があります）。

    event.intercept({
      // このナビゲーションでは DOM を更新しないため、
      // フォーカスやスクロールのリセットを許可しない
      focusReset: "manual",
      scroll: "manual",
      async handler() {
        await fetch(event.destination.url, {
          method: "POST",
          body: event.formData,
        });
        // {history: 'replace'} を指定して再度ナビゲーションし、
        // 完了を示すために URL を変更できる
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

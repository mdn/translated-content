---
title: NavigationPrecommitController
slug: Web/API/NavigationPrecommitController
l10n:
  sourceCommit: 77ea71add6054857698eb7ac1bfec8c7afe9ad4f
---

{{APIRef("Navigation API")}}

**`NavigationPrecommitController`** は {{domxref("Navigation API", "ナビゲーション API", "", "nocode")}} のインターフェイスで、ナビゲーションの[事前コミットハンドラー](/ja/docs/Web/API/NavigateEvent/intercept#precommithandler)コールバックに引数として渡されます。

このコールバックは、ナビゲーションがコミットされる前（移動先の URL がブラウザーに実際に表示される前）に必要なナビゲーションの変更を処理するために使用されます。必要に応じてナビゲーションをキャンセルしたり、別の場所へリダイレクトしたりできます。
このインターフェイスは、新しい URL へリダイレクトして履歴と状態を更新するメソッド、およびコミット後のナビゲーション動作を動的に構成するメソッドを提供します。

{{InheritanceDiagram}}

## インスタンスメソッド

- {{domxref("NavigationPrecommitController/addHandler", "addHandler()")}}
  - : ナビゲーションがコミットされた後に実行されるハンドラーコールバック関数を追加します。[`options.handler`](/ja/docs/Web/API/NavigateEvent/intercept#handler) 引数を使用して {{domxref("NavigateEvent.intercept()")}} に追加された場合と同様に動作します。
- {{domxref("NavigationPrecommitController.redirect", "redirect()")}}
  - : ブラウザーを指定された URL にリダイレクトし、履歴の動作と必要な状態情報を指定します。

## 解説

{{domxref("NavigateEvent.intercept()")}} メソッドを介して同一文書ナビゲーションの動作を指定する場合、[`precommitHandler`](/ja/docs/Web/API/NavigateEvent/intercept#precommithandler) コールバックを介してナビゲーションの事前コミット処理を指定できます。事前コミット処理は、進行中のナビゲーションを変更またはキャンセルしたり、ナビゲーションが進行中でコミット前の間に処理を実行したりするために使用します（[基本的な事前コミットナビゲーションの例](#基本的な事前コミットナビゲーションの例)を参照）。

リダイレクトの動作を指定するには、`precommitHandler` コールバック関数に渡される `NavigationPrecommitController` オブジェクトを使用します。
関数本体内で `NavigationPrecommitController.redirect()` メソッドを呼び出すことができます。このメソッドは、リダイレクト先の URL、必要な履歴の動作と状態情報を含むオブジェクトを引数として受け取ります。

ナビゲーションがコミットされた後は、コンテンツの取得とレンダリングなどの処理を実行するために、コミット後ハンドラーコールバックを実行できます。
コミット後のナビゲーションコードが `precommitHandler` 内で実行時に収集されたデータに依存する場合は、事前コミットハンドラー内で {{domxref("NavigationPrecommitController/addHandler", "addHandler()")}} を呼び出し、このコミット後ハンドラーコールバックを動的に追加できます。
コミット後のコードが事前コミットコードから独立している場合は、代わりに [`handler`](/ja/docs/Web/API/NavigateEvent/intercept#handler) コールバックを {{domxref("NavigateEvent.intercept()")}} メソッドに渡すことができます。

詳しくは [`intercept()` の解説](/ja/docs/Web/API/NavigateEvent/intercept#解説)を参照してください。

## 例

### 基本的な事前コミットナビゲーションの例

次のスニペットは、ユーザーが制限されたページへ移動し、サインインしていない場合にブラウザーをサインインページへリダイレクトする方法を示しています。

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

### 事前コミット動作に条件付きのハンドラーを追加

これは前の例を少し変更したもので、リダイレクト後にサインインページへ移動した理由を示すメッセージをユーザーに表示します。
事前コミットハンドラー内で `addHandler()` を使用して、メッセージを表示するコミット後ハンドラーを追加します。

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

このアプローチには、リダイレクトがコミットされた場合にのみハンドラーが実行されるという利点があります。
[`options.handler`](/ja/docs/Web/API/NavigateEvent/intercept) を `intercept()` に渡してハンドラーを追加した場合は、すべてのイベントでハンドラーが実行されます。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Modern client-side routing: the Navigation API](https://developer.chrome.com/docs/web-platform/navigation-api/)<sup>(英語)</sup>

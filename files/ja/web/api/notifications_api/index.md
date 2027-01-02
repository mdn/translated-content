---
title: 通知 API
slug: Web/API/Notifications_API
l10n:
  sourceCommit: 66be0a23be754791266009f1044e2238c27332b4
---

{{DefaultAPISidebar("Web Notifications")}}{{securecontext_header}} {{AvailableInWorkers}}

通知 API を使用すると、ウェブページはエンドユーザーに表示するシステム通知を制御できます。

## 概要と使い方

ウェブ通知は、ウェブアプリでイベントが発生したときにユーザーへ知らせるためのメッセージボックスです。ウェブ通知はオペレーティングシステムのネイティブ通知システムによってレンダリングされるため、そのプラットフォーム上のほかのアプリの通知と同じように表示されます。
ウェブ通知は基盤となる OS によってレンダリングされるため、最上位の閲覧コンテキストのビューポートの外にあり、ユーザーがタブを切り替えたり別のアプリに移動していても表示できます。

### 永続的通知と非永続的通知

通知 API は、2 種類の通知に対応しています。

- **非永続的通知**は、ウェブページやタブなどの閲覧コンテキスト内で作成されます。
  通知の存続期間はページの存続期間に結び付けられます。ページが閉じられると、その通知を操作できなくなります。

  {{domxref("Notification.Notification","Notification()")}} コンストラクターを使用して作成され、{{domxref("Notification/click_event", "click")}} などのイベントを `Notification` インスタンス上で直接発生させます。

- **永続的通知**はサービスワーカーから作成され、個々のページの存続期間を超えて操作可能な状態を維持できます。

  サービスワーカー内で {{domxref("ServiceWorkerRegistration.showNotification()")}} を呼び出すことで作成され、{{domxref("ServiceWorkerGlobalScope")}} 上で {{domxref("ServiceWorkerGlobalScope/notificationclick_event", "notificationclick")}} イベントと {{domxref("ServiceWorkerGlobalScope/notificationclose_event", "notificationclose")}} イベントを発生させます。

> [!NOTE]
> モバイル端末でコードを実行する必要がある場合は、永続的通知を**使用しなければなりません**。
> {{domxref("Notification.Notification","Notification()")}} コンストラクターは、ほとんどのモバイルブラウザーで {{jsxref("TypeError")}} を発生させます。

### 通知にはユーザーの許可が必要

通知を使用するには、ユーザーが現在のオリジンにシステム通知を表示する許可を与える必要があります。
これは一般的に、アプリやサイトの初期化時に {{domxref("Notification.requestPermission_static", "Notification.requestPermission()")}} メソッドを使用して行われます。
このメソッドは、マウスクリックを処理する場合など、ユーザーの操作を処理する場合にのみ呼び出すべきです。
例:

```js
btn.addEventListener("click", () => {
  let promise = Notification.requestPermission();
  // 許可待ち
});
```

これにより、次のようなリクエストダイアログが起動します。

![オリジンからの通知を許可するかどうかをユーザーに要求するダイアログボックス。通知を許可しない、または許可するオプションがあります。](screen_shot_2019-12-11_at_9.59.14_am.png)

ここでユーザーは、このオリジンからの通知を許可するか、ブロックするかを選択できます。
一度選択すると、その設定は一般的に現在のセッション中保持されます。

### 通知の表示と処理

通知は {{domxref("Notification.Notification","Notification()")}} コンストラクターを使用して作成します。
必須の title 引数を渡し、任意で text direction、本文テキスト、表示アイコン、再生する通知音などのオプションを指定する引数を渡せます。

例えば、次のコードは、通知が受け入れられた場合に開く URL を指定する [`navigate`](/ja/docs/Web/API/Notification/Notification#navigate) オプションを設定する通知を作成する方法を示しています（通知アクションを処理するクリックハンドラーを定義することもできます）。

```js
if (Notification.permission === "granted") {
  const notification = new Notification("New message from Alice", {
    body: "Hey, are you free for lunch?",
    navigate: "/messages/alice",
  });
}
```

その他の使用例については、[通知 API の使用](/ja/docs/Web/API/Notifications_API/Using_the_Notifications_API)を参照してください。

## インターフェイス

- {{domxref("Notification")}}
  - : 通知オブジェクトを定義します。
    操作すると、{{domxref("Notification.navigate", "navigate")}} URL が設定されていない場合、非永続的通知は {{domxref("Notification.click_event", "click")}} イベントを発生させます。設定されている場合は、ユーザーエージェントが代わりにその URL に移動します。
- {{domxref("NotificationEvent")}}
  - : {{domxref("ServiceWorker")}} の {{domxref("ServiceWorkerGlobalScope")}} に配信された通知イベントを表します。

### 他インターフェイスへの拡張

- {{domxref("ServiceWorkerGlobalScope/notificationclick_event", "notificationclick")}} イベント
  - : 表示された永続的通知をユーザーがクリックすると発生します。{{domxref("Notification.navigate", "navigate")}} URL が設定されている場合は発生しません。
- {{domxref("ServiceWorkerGlobalScope/notificationclose_event", "notificationclose")}} イベント
  - : 表示された通知をユーザーが閉じたときに発生します。
- {{domxref("ServiceWorkerRegistration.getNotifications()")}}
  - : 現在のオリジンから現在のサービスワーカー登録を経由して作成された順番で、通知の一覧を返します。
- {{domxref("ServiceWorkerRegistration.showNotification()")}}
  - : リクエストされたタイトルで通知を表示します。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [通知 API の使用](/ja/docs/Web/API/Notifications_API/Using_the_Notifications_API)

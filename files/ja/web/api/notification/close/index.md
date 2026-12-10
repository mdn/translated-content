---
title: "Notification: close() メソッド"
short-title: close()
slug: Web/API/Notification/close
l10n:
  sourceCommit: a4fcf79b60471db6f148fa4ba36f2cdeafbbeb70
---

{{APIRef("Web Notifications")}}{{securecontext_header}} {{AvailableInWorkers}}

**`close()`** は {{domxref("Notification")}} インターフェイスのメソッドで、以前に表示された通知を閉じたり削除したりするために使用されます。

> [!NOTE]
> この API は、一定時間後に通知を画面から消すだけの目的で使用すべきではありません。
> このメソッドは通知トレイからも通知を削除するため、通知が最初に表示された後にユーザーがそれとやりとりできなくなります。
> この API は、関連性がなくなった通知を削除するために使用します（例えば、メッセージアプリの場合はウェブページ上でユーザーが通知をすでに読んだとき、音楽アプリの場合は次の曲がすでに再生されているときです）。

## 構文

```js-nolint
close()
```

### 引数

なし。

### 返値

なし ({{jsxref("undefined")}})。

## 例

次のスニペットでは、関数が呼び出されると `options` オブジェクトを作成し、それから新しい通知を作成します。
関数の末尾では、{{domxref("EventTarget.addEventListener","addEventListener()")}} 関数内で `close()` も呼び出し、関連するコンテンツがウェブページで読まれたときに通知を削除します。

```js
function spawnNotification(theBody, theIcon, theTitle) {
  const options = {
    body: theBody,
    icon: theIcon,
  };

  const n = new Notification(theTitle, options);
  document.addEventListener("visibilitychange", () => {
    if (document.visibilityState === "visible") {
      // タブが表示状態になったら、古い通知を削除
      n.close();
    }
  });
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [通知 API の使用](/ja/docs/Web/API/Notifications_API/Using_the_Notifications_API)

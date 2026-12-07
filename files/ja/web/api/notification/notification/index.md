---
title: "Notification: Notification() コンストラクター"
short-title: Notification()
slug: Web/API/Notification/Notification
l10n:
  sourceCommit: 922949d1d9793e97e4cf9f2513a967e74b0171cf
---

{{APIRef("Web Notifications")}}{{securecontext_header}} {{AvailableInWorkers}}

**`Notification()`** コンストラクターは、ユーザー通知を表す新しい {{domxref("Notification")}} オブジェクトのインスタンスを生成します。

> [!WARNING]
> ほぼすべてのモバイルブラウザーでは、このコンストラクターを呼び出すと {{jsxref("TypeError")}} が発生します。
> 代わりに、サービスワーカーを登録し、{{domxref("ServiceWorkerRegistration.showNotification()")}} を使用する必要があります。

## 構文

```js-nolint
new Notification(title)
new Notification(title, options)
```

### 引数

- `title`
  - : 通知ウィンドウの最上部に表示される、通知のためのタイトルを定義します。
- `options` {{optional_inline}}
  - : 通知に適用するカスタム設定を含むオプションオブジェクトです。
    使用できるオプションは以下のとおりです。
    - `actions` {{optional_inline}}
      - : 未指定または空配列でなければなりません。
        `actions` は、{{domxref("ServiceWorkerRegistration.showNotification()")}} を使用してサービスワーカーから発生させた[永続的通知](/ja/docs/Web/API/Notifications_API#永続的通知と非永続的通知)でのみ対応しています。
    - `badge` {{optional_inline}}
      - : ウェブアプリケーション自体を表す小さなアイコンの URL を含む文字列です。
        バッジは、通知全体を表示する十分な空間がない場合に、ステータスバーなどのプラットフォームが使用します。
        視覚的な優先度は `icon` オプションおよび `image` オプションより低くする必要があります。
        Android では、バッジは最大 4 倍のディスプレイ解像度（約 96×96 ピクセル）に対応する必要があり、画像は自動的にモノクロのシルエットへマスクされます。
    - `body` {{optional_inline}}
      - : タイトルの下に表示される通知の本文の文字列です。
        デフォルトは空文字列です。
    - `data` {{optional_inline}}
      - : 通知に関連付ける任意のデータです。
        [構造化クローン可能](/ja/docs/Web/API/Web_Workers_API/Structured_clone_algorithm#対応している型)なデータ型であれば使用できます。
        デフォルトは `null` です。
    - `dir` {{optional_inline}}
      - : 通知を表示する方向です。
        デフォルトは `auto` で、ブラウザーの言語設定の動作を採用しますが、`ltr` または `rtl` を設定することで上書きできます（ただし、多くのブラウザーはこれらの設定を無視しているようです）。
    - `icon` {{optional_inline}}
      - : アプリのロゴやメッセージ送信者の写真など、通知を補強する小さな画像の URL を含む文字列です。
        通知のタイトルと本文とともに表示されます。
    - `image` {{optional_inline}}
      - : ニュースの写真や商品のサムネイルなど、通知の本文の内容として表示される大きな画像の URL を含む文字列です。
        画像オプション (`image`、`icon`、`badge`) の中では視覚的な優先度が最も高くなります。これら 3 種類の画像オプションの比較については、[画像の異なる通知](/ja/docs/Web/API/ServiceWorkerRegistration/showNotification#画像の異なる通知)を参照してください。
    - `lang` {{optional_inline}}
      - : {{glossary("BCP 47 language tag", "BCP 47 言語タグ")}}を表す文字列で指定される通知の言語です。
        デフォルトは空文字列です。
    - `navigate` {{optional_inline}} {{experimental_inline}}
      - : ユーザーが通知を操作したときに移動する URL を含む文字列です。
        設定されている場合、ユーザーエージェントは、{{domxref("Notification.click_event", "click")}} イベントを発生させずにこの URL に移動します。
        この値は、ページのベース URL を基準に解釈されます。
        詳細は {{domxref("Notification.navigate")}} を参照してください。
    - `renotify` {{optional_inline}}
      - : 古い通知が新しい通知に置き換えられた後、ユーザーに通知するかどうかを指定する論理値です。
        デフォルトは `false` で、通知しないことを意味します。
        `true` の場合、`tag` も設定する必要があります。
    - `requireInteraction` {{optional_inline}}
      - : 通知が自動的に閉じるのではなく、ユーザーがクリックするか解除するまでアクティブな状態を維持すべきであることを示します。
        デフォルト値は `false` です。
    - `silent` {{optional_inline}}
      - : 通知を無音にするかどうかを指定する論理値です。つまり、端末の設定に関係なく、音や振動を発生させません。
        `true` の場合は通知を無音にし、`null`（デフォルト値）の場合は端末のデフォルト設定を尊重します。
    - `tag` {{optional_inline}}
      - : 通知の識別タグを表す文字列です。
        デフォルトは空文字列です。
    - `timestamp` {{optional_inline}}
      - : 通知に関連付けられる時刻を表すタイムスタンプで、{{glossary("Unix time", "UNIX 時刻")}}によるミリ秒単位の数値です。
        オフラインのためにすぐ配信できなかったメッセージでは過去の時刻になることがあり、間もなく始まる会議などでは将来の時刻になることがあります。
    - `vibrate` {{optional_inline}}
      - : 通知時に端末のバイブレーションハードウェアへ発生させる[バイブレーションパターン](/ja/docs/Web/API/Vibration_API#バイブレーションパターン)です。
        指定された場合、`silent` は `true` にできません。

### 返値

{{domxref("Notification")}} オブジェクトのインスタンスです。

### 例外

- {{jsxref("TypeError")}}
  - : 以下の場合に例外が発生します。
    - コンストラクターが {{domxref("ServiceWorkerGlobalScope")}} の中で呼び出された場合。
    - `actions` オプションが設定されており、空配列ではなかった場合。
    - `silent` オプションが `true` で、`vibrate` オプションが指定されていた場合。
    - `renotify` オプションが `true` だが、`tag` オプションが空の場合。
- `DataCloneError` {{domxref("DOMException")}}
  - : 何らかの理由で `data` オプションのシリアライズに失敗した場合に発生します。

## 解説

このコンストラクターは、ユーザー通知を表す新しい {{domxref("Notification")}} オブジェクトのインスタンスを生成します。

{{domxref("Notification.requestPermission_static", "Notification.requestPermission()")}} を使用して通知を表示する許可を取得する必要があります。
プライベートブラウジングモードのページなどでは、許可を取得できない場合があります。

このコンストラクターは、ほぼすべてのモバイルブラウザーで呼び出すと {{jsxref("TypeError")}} を発生します。モバイル端末のウェブページはほとんど「バックグラウンドで実行」されないため、通知の主なユースケースであるこれらの状況が変わる可能性は低いです。
代わりに、サービスワーカーを登録し、{{domxref("ServiceWorkerRegistration.showNotification()")}} を使用する必要があります。
詳しくは [Chrome issue #481856](https://crbug.com/481856) を参照してください。

## 例

より多くの例は、{{domxref("Notification")}} ページと[通知 API の使用](/ja/docs/Web/API/Notifications_API/Using_the_Notifications_API)を参照してください。

### 基本的な例

これは、許可がすでに付与されている場合に通知を表示する基本的な例です。
モバイル端末では動作しません。

```js
if (Notification.permission === "granted") {
  const notification = new Notification("Hi there!");
}
```

### 代替として Notification() を使用

この例では、デスクトップ端末とモバイル端末の両方で通知を表示できる、より堅牢な方法を示します。

まず、{{domxref("Notification")}} が対応しているか、および許可が付与されているかを確認し、いずれかの条件を満たさない場合は早期に処理を終了します。
次に、有効なサービスワーカーがあるかを確認します。
ある場合はそれを使用して {{domxref("ServiceWorkerRegistration.showNotification()")}} を呼び出し、ない場合は代わりにコンストラクターを呼び出します。

```js
async function showNotification(title, options = {}) {
  if (!("Notification" in window)) return;
  if (Notification.permission !== "granted") return;

  // 有効な SW のみを使用し、待機による停止を避ける
  const swReg = navigator.serviceWorker?.controller
    ? await navigator.serviceWorker.getRegistration()
    : null;

  if (swReg) {
    await swReg.showNotification(title, options);
  } else {
    new Notification(title, options);
  }
}
```

モバイル端末では、ページにサービスワーカーが準備されていない場合でも、この例はまだエラーを発生させます。
アプリケーションによっては、このコードを `try...catch` ブロックで囲む必要があります。

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [通知 API の使用](/ja/docs/Web/API/Notifications_API/Using_the_Notifications_API)

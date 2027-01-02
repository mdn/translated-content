---
title: "`session.subscribe` コマンド"
short-title: subscribe
slug: Web/WebDriver/Reference/BiDi/Modules/session/subscribe
l10n:
  sourceCommit: eb950353cc947fb1c00397334b13a5f9457d734a
---

`session.subscribe` [コマンド](/ja/docs/Web/WebDriver/Reference/BiDi/Modules#コマンド)は [`session`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session) モジュールに属し、クライアントがイベントを非同期で受け取るための登録を行います。イベント単位またはモジュール単位で、すべてのコンテキストを対象にするか、特定のコンテキストに限定するかを指定できます。

## 構文

```json-nolint
/* 必須の引数あり */
{
  "method": "session.subscribe",
  "params": {
    "events": ["log.entryAdded"]
  }
}

/* 必須の引数とオプションの引数あり */
{
  "method": "session.subscribe",
  "params": {
    "events": ["log.entryAdded"],
    "contexts": ["93ee5bd6-d256-4608-a002-9a8995cc0e5f"]
  }
}
```

### 引数

`params` フィールドには次のものが含まれます。

- `contexts` {{optional_inline}}
  - : タブまたはフレームにそれぞれ対応するコンテキスト ID 文字列を 1 個以上含む配列です。
    指定した場合、これらのコンテキストとその子孫からのイベントのみを受け取ります。
    コンテキスト ID がフレームに対応する場合、そのフレームを所有する最上位コンテキスト（タブ）にサブスクリプションが作成されます。

    `userContexts` も指定されている場合、このフィールドは使用できません。

    コンテキスト ID は、[`browsingContext.getTree`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browsingContext/getTree)などのコマンドで取得できます。

- `events`
  - : イベント名の文字列を 1 個以上含む配列です。
    モジュール名（例: `"log"`）を指定するとそのモジュール内のすべてのイベントをサブスクライブし、特定のイベント名（例: `"log.entryAdded"`）を指定するとそのイベントのみをサブスクライブします。
- `userContexts` {{optional_inline}}
  - : ブラウザーコンテキストまたはコンテナーにそれぞれ対応するユーザーコンテキスト ID 文字列を 1 個以上含む配列です。
    指定した場合、これらのユーザーコンテキストのイベントのみを受け取ります。

    `contexts` も指定されている場合、このフィールドは使用できません。

    ユーザーコンテキスト ID は、[`browser.createUserContext`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser/createUserContext)や [`browser.getUserContexts`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/browser/getUserContexts)などのコマンドで取得できます。

`contexts` と `userContexts` のどちらも指定しない場合、サブスクリプションはグローバルになります。そのため、すべてのコンテキストのイベントを受け取ります。

### 返値

レスポンスの `result` フィールドは、次のフィールドを持つオブジェクトです。

- `subscription`
  - : このサブスクリプションを一意に識別する ID を含む文字列です。

### エラー

- [`invalid argument`](/ja/docs/Web/WebDriver/Reference/Errors/InvalidArgument)
  - : 次のいずれかの場合に発生します。
    - `events` 配列が空、または省略されているか、認識できないイベント名が含まれている。
    - `contexts` または `userContexts` が指定されているが空である。
    - 同じリクエストで `contexts` と `userContexts` の両方が指定されている。
    - 引数の値の型が不正である。

## 例

### イベントをグローバルにサブスクライブする

[WebDriver BiDi 接続](/ja/docs/Web/WebDriver/How_to/Create_BiDi_connection)と[アクティブなセッション](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/new)がある状態で、すべてのコンテキストの `log.entryAdded` イベントをサブスクライブするには、次のメッセージを送信します。

```json
{
  "id": 2,
  "method": "session.subscribe",
  "params": {
    "events": ["log.entryAdded"]
  }
}
```

ブラウザーは、次のようにサブスクリプション ID を応答します。

```json
{
  "id": 2,
  "type": "success",
  "result": {
    "subscription": "c7b7b3a2-1f4b-4b4e-8a1f-2a3b4c5d6e7f"
  }
}
```

### 複数のイベントをグローバルにサブスクライブする

[WebDriver BiDi 接続](/ja/docs/Web/WebDriver/How_to/Create_BiDi_connection)と[アクティブなセッション](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/new)がある状態で、`log` モジュールのすべてのイベントと `network` モジュールの特定のイベントをサブスクライブするには、次のメッセージを送信します。

```json
{
  "id": 3,
  "method": "session.subscribe",
  "params": {
    "events": ["log", "network.beforeRequestSent"]
  }
}
```

ブラウザーは、次のようにサブスクリプション ID を応答します。

```json
{
  "id": 3,
  "type": "success",
  "result": {
    "subscription": "e9d0a5c4-3h6d-6d6g-0c3h-4c5d6e7f8g9h"
  }
}
```

### タブをスコープとしてイベントをサブスクライブする

自動化にホームページ用とチェックアウトページ用の 2 つのタブがあるとします。チェックアウトタブからの `log.entryAdded` イベントのみを受け取るには、そのタブのコンテキスト ID を指定して次のメッセージを送信します。

```json
{
  "id": 4,
  "method": "session.subscribe",
  "params": {
    "events": ["log.entryAdded"],
    "contexts": ["9b4e2f1a-3c7d-4b8e-a2f5-6d1c9e3b7f4a"]
  }
}
```

ブラウザーは、次のようにサブスクリプション ID を応答します。

```json
{
  "id": 4,
  "type": "success",
  "result": {
    "subscription": "a1b2c3d4-5e6f-7a8b-9c0d-1e2f3a4b5c6d"
  }
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`session.unsubscribe`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/unsubscribe) コマンド
- [`session.new`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/new) コマンド
- [`session.end`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/end) コマンド

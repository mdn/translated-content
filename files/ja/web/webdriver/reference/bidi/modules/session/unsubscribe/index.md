---
title: "`session.unsubscribe` コマンド"
short-title: unsubscribe
slug: Web/WebDriver/Reference/BiDi/Modules/session/unsubscribe
l10n:
  sourceCommit: 9703f3f0a1ae56e4e40af5505451f96c78495cb9
---

`session.unsubscribe` [コマンド](/ja/docs/Web/WebDriver/Reference/BiDi/Modules#コマンド)は [`session`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session) モジュールに属し、サブスクリプション ID またはイベント名で [`session.subscribe`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/subscribe)を使用して登録したイベントサブスクリプションを解除します。

## 構文

```json-nolint
/* イベント名を使用 */
{
  "method": "session.unsubscribe",
  "params": {
    "events": ["log.entryAdded"]
  }
}

/* サブスクリプション ID を使用 */
{
  "method": "session.unsubscribe",
  "params": {
    "subscriptions": ["a1b2c3d4-e5f6-7890-abcd-ef1234567890"]
  }
}
```

### 引数

`params` フィールドには、次のいずれかのフィールドがあります。

- `events`
  - : サブスクリプションを解除するイベント名を指定する、1 個以上の文字列の配列です。
    文字列には、特定のイベント名（例: `"log.entryAdded"`）またはモジュール名（例: `"log"`）を指定できます。モジュール名を指定すると、クライアントはそのモジュール内のすべてのイベントからサブスクライブを解除します。
    イベント名を使用して解除できるのはグローバルサブスクリプションのみです。[`contexts`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/subscribe#contexts)または [`userContexts`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/subscribe#usercontexts)を使用して作成したサブスクリプションは解除できません。
- `subscriptions`
  - : 解除するサブスクリプションを指定する、1 個以上のサブスクリプション ID の配列です。グローバルサブスクリプションとコンテキストをスコープにしたサブスクリプションの両方を含めます。

### 返値

レスポンスの `result` フィールドは空のオブジェクト (`{}`) です。

### エラー

- [`invalid argument`](/ja/docs/Web/WebDriver/Reference/Errors/InvalidArgument)
  - : ID を使用してサブスクライブを解除する場合、サブスクリプション ID が見つかりません。
    イベント名を使用してサブスクライブを解除する場合、`events` 配列が空または省略されているか、イベント名がアクティブなグローバルサブスクリプションに一致しません。

## 例

### サブスクリプション ID を使用してサブスクライブを解除する

アクティブなサブスクリプションがある状態で、次のメッセージを送信して ID により解除します。

```json
{
  "id": 3,
  "method": "session.unsubscribe",
  "params": {
    "subscriptions": ["c7b7b3a2-1f4b-4b4e-8a1f-2a3b4c5d6e7f"]
  }
}
```

サブスクライブの解除に成功すると、ブラウザーは次のように応答します。

```json
{
  "id": 3,
  "type": "success",
  "result": {}
}
```

### イベント名を使用してグローバルにイベントのサブスクライブを解除する

`log.entryAdded` のグローバルサブスクリプションがアクティブな状態で、次のメッセージを送信すると、そのイベントの受け取りを停止します。

```json
{
  "id": 4,
  "method": "session.unsubscribe",
  "params": {
    "events": ["log.entryAdded"]
  }
}
```

サブスクライブの解除に成功すると、ブラウザーは次のように応答します。

```json
{
  "id": 4,
  "type": "success",
  "result": {}
}
```

### イベント名を使用してグローバルに複数のイベントのサブスクライブを解除する

グローバルサブスクリプションがアクティブな状態で、次のメッセージを送信して `log` モジュール内のすべてのイベントと `network` モジュールの特定のイベントのサブスクライブを解除します。

```json
{
  "id": 5,
  "method": "session.unsubscribe",
  "params": {
    "events": ["log", "network.beforeRequestSent"]
  }
}
```

サブスクライブの解除に成功すると、ブラウザーは次のように応答します。

```json
{
  "id": 5,
  "type": "success",
  "result": {}
}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [`session.subscribe`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/subscribe) コマンド
- [`session.new`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/new) コマンド
- [`session.end`](/ja/docs/Web/WebDriver/Reference/BiDi/Modules/session/end) コマンド

---
title: Forward
short-title: Forward
slug: Web/WebDriver/Reference/Classic/Commands/Forward
l10n:
  sourceCommit: 421a9c26127cf11e33e72184b14656c9d406294d
---

_Forward_ [コマンド](/ja/docs/Web/WebDriver/Reference/Classic/Commands)は [WebDriver](/ja/docs/Web/WebDriver) API に属し、閲覧履歴の次のページに移動します。ブラウザーの進むボタンをクリックすること、または JavaScript で {{domxref("History.forward()")}} を呼び出すことと同等です。

## 構文

| メソッド                                           | URI テンプレート                |
| -------------------------------------------------- | ------------------------------- |
| [`POST`](/ja/docs/Web/HTTP/Reference/Methods/POST) | `/session/{session id}/forward` |

### URL 引数

- `session id`
  - : セッションの識別子です。

### 返値

成功時は `null` です。

### エラー

- [`invalid session id`](/ja/docs/Web/WebDriver/Reference/Errors/InvalidSessionID)
  - : セッションが存在しません。
- `no such window`
  - : [`window`](/ja/docs/Web/API/Window)オブジェクトが破棄されています。タブまたはウィンドウが閉じられたことを示します。
- `timeout`
  - : タイムアウトが期限切れになる前にナビゲーションが完了しませんでした。

## 例

### 閲覧履歴で次に進む

WebDriver サーバーが `localhost:4444` で動作していて、アクティブなセッションが少なくとも 2 ページに移動した後で戻ったとします。次のページに進むには、`forward` コマンドを使用し、[新しいセッション](/ja/docs/Web/WebDriver/Reference/Classic/Commands/NewSession)のレスポンスから得た `sessionId` に `ID` を置き換えます。

```bash
curl -i -H "Content-Type: application/json" -d '{}' http://localhost:4444/session/ID/forward
```

サーバーは、成功を示す null 値を応答します。

```http
HTTP/1.1 200 OK
content-type: application/json; charset=utf-8

{"value":null}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}

## 関連情報

- [Back コマンド](/ja/docs/Web/WebDriver/Reference/Classic/Commands/Back)
- [Refresh コマンド](/ja/docs/Web/WebDriver/Reference/Classic/Commands/Refresh)

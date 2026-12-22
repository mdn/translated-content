---
title: Back
short-title: Back
slug: Web/WebDriver/Reference/Classic/Commands/Back
l10n:
  sourceCommit: 421a9c26127cf11e33e72184b14656c9d406294d
---

_Back_ [コマンド](/ja/docs/Web/WebDriver/Reference/Classic/Commands)は [WebDriver](/ja/docs/Web/WebDriver) API に属し、閲覧履歴の前のページに移動します。ブラウザーの戻るボタンをクリックすること、または JavaScript で {{domxref("History.back()")}} を呼び出すことと同等です。

## 構文

| メソッド                                           | URI テンプレート             |
| -------------------------------------------------- | ---------------------------- |
| [`POST`](/ja/docs/Web/HTTP/Reference/Methods/POST) | `/session/{session id}/back` |

### URL 引数

- `session id`
  - : セッションの識別子です。

### 返値

成功時は `null` です。

### エラー

- [`invalid session id`](/ja/docs/Web/WebDriver/Reference/Errors/InvalidSessionID)
  - : セッションが存在しません。
- `no such window`
  - : タブまたはウィンドウが閉じられたことを示す、破棄された [`window`](/ja/docs/Web/API/Window) オブジェクトです。
- `timeout`
  - : タイムアウトが期限切れになる前にナビゲーションが完了しませんでした。

## 例

### 閲覧履歴で戻る

WebDriver サーバーが `localhost:4444` で動作していて、アクティブなセッションが少なくとも 2 ページに移動したとします。前のページに戻るには、`back` コマンドを使用し、[新しいセッション](/ja/docs/Web/WebDriver/Reference/Classic/Commands/NewSession)のレスポンスから得た `sessionId` に `ID` を置き換えます。

```bash
curl -i -H "Content-Type: application/json" -d '{}' http://localhost:4444/session/ID/back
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

- [Forward コマンド](/ja/docs/Web/WebDriver/Reference/Classic/Commands/Forward)
- [Refresh コマンド](/ja/docs/Web/WebDriver/Reference/Classic/Commands/Refresh)

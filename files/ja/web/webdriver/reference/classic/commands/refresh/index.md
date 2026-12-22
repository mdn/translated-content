---
title: Refresh
short-title: Refresh
slug: Web/WebDriver/Reference/Classic/Commands/Refresh
l10n:
  sourceCommit: 421a9c26127cf11e33e72184b14656c9d406294d
---

_Refresh_ [コマンド](/ja/docs/Web/WebDriver/Reference/Classic/Commands)は [WebDriver](/ja/docs/Web/WebDriver) API に属し、アクティブなブラウジングコンテキストの現在のページを再読み込みします。ブラウザーの再読み込みボタンをクリックすること、または JavaScript で {{domxref("Location.reload()")}} を呼び出すことと同等です。

## 構文

| メソッド                                           | URI テンプレート                |
| -------------------------------------------------- | ------------------------------- |
| [`POST`](/ja/docs/Web/HTTP/Reference/Methods/POST) | `/session/{session id}/refresh` |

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
- `unexpected alert open`
  - : モーダルダイアログが開いていて、この操作をブロックしています。

## 例

### 現在のページを再読み込みする

WebDriver サーバーが `localhost:4444` で動作していて、アクティブなセッションがページに移動したとします。現在のページを再読み込みするには、`refresh` コマンドを使用し、[新しいセッション](/ja/docs/Web/WebDriver/Reference/Classic/Commands/NewSession)のレスポンスから得た `sessionId` に `ID` を置き換えます。

```bash
curl -i -H "Content-Type: application/json" -d '{}' http://localhost:4444/session/ID/refresh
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
- [Forward コマンド](/ja/docs/Web/WebDriver/Reference/Classic/Commands/Forward)

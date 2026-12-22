---
title: Get Title
short-title: Get Title
slug: Web/WebDriver/Reference/Classic/Commands/GetTitle
l10n:
  sourceCommit: 421a9c26127cf11e33e72184b14656c9d406294d
---

_Get Title_ [コマンド](/ja/docs/Web/WebDriver/Reference/Classic/Commands)は [WebDriver](/ja/docs/Web/WebDriver) API に属し、現在の最上位ブラウジングコンテキストの文書タイトルを返します。JavaScript で {{domxref("Document.title")}} プロパティの値を読み取ることと同等です。

## 構文

| メソッド                                         | URI テンプレート              |
| ------------------------------------------------ | ----------------------------- |
| [`GET`](/ja/docs/Web/HTTP/Reference/Methods/GET) | `/session/{session id}/title` |

### URL 引数

- `session id`
  - : セッションの識別子です。

### 返値

現在の文書のタイトルを含む文字列です。{{domxref("Document.title")}} の値と同等です。

### エラー

- [`invalid session id`](/ja/docs/Web/WebDriver/Reference/Errors/InvalidSessionID)
  - : セッションが存在しません。
- `no such window`
  - : [`window`](/ja/docs/Web/API/Window)オブジェクトが破棄されています。タブまたはウィンドウが閉じられたことを示します。

## 例

### ページタイトルの取得

WebDriver サーバーが `localhost:4444` で動作していて、アクティブなセッションが `https://example.org` に移動したとします。[新しいセッション](/ja/docs/Web/WebDriver/Reference/Classic/Commands/NewSession)のレスポンスから得た `sessionId` に `ID` を置き換えて、次のコマンドを使用すると文書タイトルを取得できます。

```bash
curl -i http://localhost:4444/session/ID/title
```

サーバーは、次のように文書タイトルを応答します。

```http
HTTP/1.1 200 OK
content-type: application/json; charset=utf-8

{"value":"Example Domain"}
```

## 仕様書

{{Specifications}}

## ブラウザーの互換性

{{Compat}}
